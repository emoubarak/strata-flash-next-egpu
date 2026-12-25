# Qwen3.8-Flash-Next 180B (Strata) on one consumer GPU over OCuLink

Full working configs, benchmark scripts and dated results for **Qwen3.8-Flash-Next 180B (~6B active)** run with
[Strata](https://github.com/Niko1221/Strata) on a mini PC (Ryzen 7 8845HS, 64 GB RAM) whose only strong GPU sits in an
OCuLink dock (PCIe Gen4 x4). One folder per card, same machine and same cable.

![Same mini PC and cable: 8 GB card against 20 GB card](rtx-3080-20gb/img/8gb-vs-20gb.png)

| Folder | Card | Prompt read | Generation | Context | Strata |
|---|---|---:|---:|---:|---|
| [`rtx-3080-20gb/`](rtx-3080-20gb/README.md) | RTX 3080 20 GB | ~2,000 t/s | 110-204 t/s | 262k | 0.2.9 |
| [`rtx-3060-ti-8gb/`](rtx-3060-ti-8gb/README.md) | RTX 3060 Ti 8 GB | ~390 t/s | 55 t/s, 82 on a rewrite | 64k | 0.1.43 |

Each folder holds its own `README.md` (settings and why, traps, how to reproduce), `config/`, `bench/` and `results/`.
Start with the folder of the card closest to yours.

The RTX 3080 results were published in `emoubarak/strata-flash-next-rtx3080-20gb` until December 2026; that repository
is archived and keeps the earlier history.

## License

MIT.
