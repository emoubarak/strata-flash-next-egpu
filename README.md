# Qwen3.8-Flash-Next 180B (Strata) on RTX 3060 Ti 8 GB over OCuLink

![390 t/s prompt read · 55 t/s generation · 82 t/s rewrite · 6.68 GB/s link](img/hero.svg)

Dated speed measurements and the full working config for **Qwen3.8-Flash-Next 180B (~6B active)**
run with [Strata](https://github.com/Niko1221/Strata) on a mini PC whose only strong GPU is an
**RTX 3060 Ti 8 GB attached over OCuLink (PCIe Gen4 x4)**. For anyone who wants to run a large MoE model on an 8 GB
card and needs the settings and the speeds to expect.

> **Follow-up (Nov 2026):** same mini PC and cable with an RTX 3080 20 GB and Strata 0.2.9, prompt reads ~2,000 t/s
> and generation 110-204 t/s: [emoubarak/strata-flash-next-rtx3080-20gb](https://github.com/emoubarak/strata-flash-next-rtx3080-20gb).

The speeds in the Speed table were measured on this machine with the prompts in `bench/`; their raw runs are in
`results/`, dated in the filenames. The setting sweeps, quality scores and PCIe bandwidth come from lab notes; their
raw runs are not kept in `results/`.

## Scope

- Owns: benchmark scripts, the retained config and dated results for one machine with an RTX 3060 Ti 8 GB.
- Does not: include the Strata engine or model weights, or promise the same speeds on other hardware.

## Data sources

External pages checked 2026-12-24.

- Speeds and scores: measured locally (see the note above on which raw runs are kept).
- Engine: [Strata](https://github.com/Niko1221/Strata) on GitHub.
- Weights: [GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF) and the optional [refusal direction](https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF) on Hugging Face.

## Hardware

| Part | Detail |
|---|---|
| PC | Minisforum EliteMini, Ryzen 7 8845HS (8C/16T), 64 GB DDR5 (60.6 GiB seen by Linux) |
| eGPU | RTX 3060 Ti 8 GB in an OCuLink dock, PCIe **Gen4 x4**, measured 6.68 GB/s host→device (`cudaMemcpy`, 48 MiB blocks) |
| CPU governor | `performance`, boost on (only remaining knob: BIOS PPT limit, untouched) |
| RAM used by Strata | ~41–45 GiB experts + VRAM (stop memory-hungry neighbours before starting) |

## Software

| Part | Version |
|---|---|
| OS | Fedora 44 Workstation, kernel 7.2.9 |
| NVIDIA driver / CUDA | 615.78 / CUDA 13.4 (engine built with it) |
| Python | 3.14 (Strata venv) |
| Strata engine | commit `7695859a` (reports 0.1.43), CUDA backend built from source |

## Model files (~66 GB)

| File | Source |
|---|---|
| `Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001/2-of-00002.gguf` (37.6 + 28.8 GB) | [ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF), `Q2_0` subfolder, revision `ed59f92` (2026-09-29) |
| MTP draft head (`mtp/rt/`, 0.9 GB) | downloaded by Strata `setup.py` for the Q2_0 pack |
| Pack + tokenizer (`packs/q2_0/`) | downloaded by Strata `setup.py` for the Q2_0 pack |
| Refusal direction (480 KB, optional) | [alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF](https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF) |

`./setup.sh --family qwen --model Q2_0` fetches weights, MTP head and pack. The refusal direction is a separate
download (see Reproduce). It removes the model's refusal behaviour by projecting that direction out of the residual
stream at layers 4-44 (`--cvec-mode project`). For the stock model, delete the `--control-vector*` and `--cvec*`
arguments from the config.

## Retained config

`config/strata-q2_0.template.json` (replace `$HOME`). Set by `./setup.sh --calibrate` on this machine
(~35 min) plus the sweeps below. Serve with:

```sh
cd ~/src/strata
export STRATA_PREFILL_CPU_SHARE=1   # REQUIRED, see trap #1
.venv/bin/python serve/server.py --engine strata --config strata-q2_0-bench.json --port 18090
```

| Setting | Value | Why |
|---|---|---|
| `--max-context` | 65536 | 32k→64k costs ~6% write, doubles the window; 128k refused (503, 98 MiB VRAM free) |
| `--kv` | int8 | |
| `--prefill` | auto (→ 2048) | auto already picks the max the VRAM allows; explicit 4096/8192 get clamped to 2048 |
| `--spec 4 --spec-min-p 0.5` + MTP head | speculative decoding on | 0.5 beats 0.3 (57.6) and 0.7 (62.5) at 63.2 t/s calibration |
| `--pcie-frac 0` | no expert streaming over PCIe during decode | 60.9 vs 56.0 (0.2) / 40.5 (0.35) / … / 20.0 (1.0): even at 6.68 GB/s, PCIe copies lose |
| `--pool-workers 4` | | 2→54.1, 4→58.2, 5→55.1, 7→59.0 (single shots); re-benched 7 flat at 4 |
| `--adapt-every 1 --adapt-swaps 160 --adapt-decay 0.97` | adaptive expert cache | 67.8 vs 66.3 (swaps 80) vs 62.3 (default) on the calibration test |
| `--expert-cache auto` | 839 slots @64k (1212 @32k) | |
| `fit_max_tokens: true` | shrink `max_tokens` instead of refusing oversized requests | |
| cvec | refusal direction removed, layers 4–44 | optional |

![PCIe share sweep: 0 wins even at 6.68 GB/s](img/pcie-frac.svg)

## Speed (Gen4 link, 64k, retained config)

Prompts: `bench/prompt-benchmark.md` (Strata DETAILS.md excerpt, 7,893 tokens), a short GPU-programming poem, and a
rewrite of `bench/rewrite-source.py`. `wall` includes HTTP overhead; prompt read and generation come from the engine log.

| Test | Prompt read | Generation | Drafts accepted |
|---|---|---:|---|
| Poem, 3 runs on each of Oct 13 and Oct 14 | short prompt | 50-59 t/s (median 55) | 52-65% |
| Long prompt, 7,893 tokens (Oct 13 and 14) | **~390 t/s** (~20 s) | 51-55 t/s | 63-72% |
| Code rewrite, 931 tokens (Oct 14) | ~209 t/s | **82 t/s**, faithful | 658/676 (**97%**) |

`rewrite-source.py` was edited after these runs (portable paths), so a new rewrite run reads a slightly different
number of tokens. Its French comments are part of the frozen input. The raw files use two French keys:
`reecriture` (rewrite) and `fidele` (faithful).

History: on the earlier Gen3-bridged link (1.1 GB/s) the long prompt read at 85 t/s and generation ran at 37-55 t/s
([raw run](https://github.com/emoubarak/strata-flash-next-egpu/blob/7d575ad/results/v043-calibre-cpushare1-20261012-0148.json)).
Strata 0.1.41 wrote 19-23 t/s
([raw run](https://github.com/emoubarak/strata-flash-next-egpu/blob/7d575ad/results/q2_0-cpushare1-20261009-2311.json)).
Compared with that Gen3 run, the Gen4 32k run (`results/gen4-32k-20261013.json`) reads ×4.7 as fast and writes 7%
(poem median) to 15% (long prompt) faster: generation is CPU/VRAM-bound, which is why `--pcie-frac 0` still wins at 6.68 GB/s.

![Gen3 bridged vs Gen4: reads x4.7, writes +15%](img/gen3-vs-gen4.svg)

## Variants tested, all rejected

Also tried, no measurable effect, config unchanged: `--pool-workers` 7, `--adapt-swaps` 320,
`--spec-min-p` 0.6, explicit `--prefill` 4096/8192 (clamped to 2048 by VRAM), `--lookup-chain` 2
(MTP already accepts 97% on rewrites), `--pool-workers` 8/15, `STRATA_PREFILL_CPU_SHARE=0.7`,
`--batch 2`, THP `always`, expert profile on code. Obsolete: `perf-ryzen` branch, v0.1.41 runs.
Strata on the 780M iGPU (HIP build) was 4-5× slower (10 t/s write).
`results/` keeps the reference runs only.

## Quality (same weights)

| Test | Score |
|---|---|
| MATH-500, 20 hardest (level 5), greedy, no thinking | **16/20** (Qwen3.6-35B Q4: 13/20 same day) |
| HumanEval, first 40 | 39/40 |
| In-house 20-decision agentic exam | 18/20 (same as Qwen3.6-35B, but ~22 s/decision: it re-reads multi-k-token prompts) |

## Reproduce

The commands below install Strata, fetch the model and apply the config. `$REPO` is your clone of this repository.
The config template expects the model files in `~/.local/share/strata` (`--data-dir` below; Strata's default is
`Strata-data` next to the checkout). It is copied to `strata-q2_0-bench.json` so that the config written by setup
(`strata-q2_0.json`) stays untouched.

```sh
REPO=$PWD                                             # run from the root of this repository
git clone https://github.com/Niko1221/Strata ~/src/strata
cd ~/src/strata && git checkout 7695859a
./setup.sh --family qwen --model Q2_0 --no-start --data-dir ~/.local/share/strata   # ~66 GB download + CUDA build
./setup.sh --calibrate --yes --data-dir ~/.local/share/strata                          # ~35 min here; starts the model when done, stop it with Ctrl+C
mkdir -p ~/.local/share/strata/cvec     # optional refusal direction used by the config template
curl -fL -o ~/.local/share/strata/cvec/Huihui-Qwen3.8-Flash-Next-refusal-direction-r.gguf \
  https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF/resolve/main/Huihui-Qwen3.8-Flash-Next-refusal-direction-r.gguf
sed "s|\$HOME|$HOME|g" "$REPO/config/strata-q2_0.template.json" > strata-q2_0-bench.json
STRATA_PREFILL_CPU_SHARE=1 .venv/bin/python serve/server.py --engine strata --config strata-q2_0-bench.json --port 18090
```

In a second terminal, from this repository:

```sh
python3 bench/bench_strata.py 18090 ~/src/strata/strata-q2_0.log mylabel    # poem and long prompt
python3 bench/bench_lookup.py 18090 ~/src/strata/strata-q2_0.log mylabel    # file rewrite
```

Both scripts write their JSON into `bench/`. Needs ~46 GiB free RAM and the whole card. First start takes minutes
(38 GB expert load). The repository has no test suite: it holds a config, benchmark scripts and their results.

## Traps

1. **`STRATA_PREFILL_CPU_SHARE=1` is load-bearing.** Without it the engine picks prefill chunk 512
   instead of 2048 (264 borrowed cache slots vs 701, same 839 slots / 420 MiB free) and long reads
   drop to ~140 t/s.
2. Check `prompt chunk auto:` in the engine log after every start: `2048 tokens` = healthy baseline,
   `512` = broken env. All numbers here are chunk-2048.
3. VRAM ceiling: 9+ expert layers on the RTX = `cudaMalloc failed` (7605/8192 MiB used at 6 layers).
4. 128k context refuses in 503 (`the GPU is in use by another program`): 213 cache slots, 98 MiB free.
5. `nvidia-smi` disagrees with the kernel driver after an update without reboot (NVML mismatch):
   reboot before trusting GPU monitoring (CUDA itself keeps working).

## License

MIT. Benchmark prompt excerpt (`bench/prompt-benchmark.md`) is from Strata's DETAILS.md
([Niko1221/Strata](https://github.com/Niko1221/Strata), MIT).
