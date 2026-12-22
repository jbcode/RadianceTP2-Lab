# Legacy 4x R9700 TP4 Benchmark Archive

**This directory is a legacy reference archive of the 4x R9700 TP4 lab. It is NOT a source of 2x TP2 numbers, and none of its 4x runs may be relabelled as 2x results.**

## What is here

- [`history.json`](history.json) — verbatim copy of the previous 4x-era ledger (schema 1, 636 runs across 9 models, timestamps 2026-11-15 through 2026-12-21). Its `hardware` field still reads `4x AMD Radeon AI PRO R9700 (128 GiB VRAM, gfx1201, ROCm 7.2, 210 W / -70 mV)`, and every run's numbers, labels, timestamps and metadata are untouched. The archive includes the two-card TP2 Hemmingway entries described below; the rest are 4x-era reference data.
- [`summary.svg`](summary.svg) — verbatim copy of the original 4x summary chart generated from that ledger (`RadianceTP4-Lab · 4x R9700, 128 GiB VRAM, 210 W`).

## What it is not

- **Not 2x measurements.** The current lab is **2x AMD Radeon AI PRO R9700 (64 GiB VRAM, gfx1201, ROCm 7.2, 210 W / -70 mV), TP2**. The live 2x ledger is [`../history.json`](../history.json) and its chart is [`../summary.svg`](../summary.svg); those contain only the two verified 2x-card runs.
- **Not current config paths.** The archived `models` metadata is preserved verbatim and still names the original `configs/tp4-*.yaml` paths. Those 4x files now live under `configs/legacy/`; current 2x configs use `configs/tp2-*.yaml`.
- **Not a rendering source for the current script.** `scripts/record_benchmark.py` now carries the 2x TP2 model catalog and 2x/TP2 chart branding. It refuses to modify or render this archive (`--history docs/benchmarks/legacy-tp4/history.json` exits with an error) so 4x numbers cannot be stamped with 2x branding. Use the preserved [`summary.svg`](summary.svg) for the old 4x chart.

## The one carried-forward entry

The archive contains the two-card TP2 `all_vram` baseline run that is the only entry copied into the new 2x ledger:

- `hemmingway-1.5__20261220T0701Z__v2.11.0+wave1` — TP2 run on two R9700 cards, v2.11.0 baseline retained; 133.1 tok/s weighted decode, 3,869.6 tok/s 16K cold prefill, 87.2 ms TTFT p50, 26.3 ms update p99. Its numbers and timestamp are unchanged; only the label/notes in the new 2x ledger were clarified to say TP2 two-card run.

The archive also holds an earlier Hemmingway TP2-baseline entry (`hemmingway-1.5__20261220T0448Z__v2.11.0_+_AQL_fix`); it remains archive-only and is not part of the verified 2x ledger. Every other archive entry is excluded from the 2x ledger; treat all of it as legacy 4x TP4 reference data, not as 2x results.

## Verification

Archive taken 2026-12-22 without editing either file:

- `history.json`: 1,113,957 bytes, SHA-256 `adb10211e70073b955ddf4e6258bedd23674220cd12fe6c7c390156bd9d301ed` (identical to the pre-archive root file).
- `summary.svg`: 9,061 bytes, SHA-256 `8c3506c7bd5330c42f8ea8275f3a04e06216174bfde23114b08f0d505f41e29a` (identical to the pre-archive root file).
