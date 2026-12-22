# Benchmark Ledgers

- [`history.json`](history.json) is the **active RadianceTP2-Lab ledger** for the 2x R9700 TP2 setup. It contains only genuinely verified 2x-card runs:
  - Hemmingway 1.5, TP2 all_vram baseline retained from v2.11.0 (133.1 tok/s decode, 3,869.6 tok/s 16K prefill).
  - DeepSeek V4.1 Flash 1214 V2, TP2 + 128 GiB host RAM (58.3 tok/s decode, 3,040.0 tok/s 16K prefill, 64.6 tok/s at c=2). This is an aggregate summary from [`docs/merges/2026-12-21-ds41-v2-phase-b-wave7c.md`](../merges/2026-12-21-ds41-v2-phase-b-wave7c.md); the raw BetterBench JSON was not archived, so only reported fields are present and the timestamp is date-only.
- [`summary.svg`](summary.svg) is regenerated from the 2x ledger by [`scripts/record_benchmark.py`](../../scripts/record_benchmark.py). It deliberately omits models without a verified 2x run.
- [`legacy-tp4/`](legacy-tp4/) preserves the former 4x-era ledger and chart verbatim (636 historical runs, mostly 4x TP4, including the carried-forward TP2 Hemmingway baseline and one earlier TP2 archive-only entry). Those are **legacy references, not new 2x measurements**; see its [README](legacy-tp4/README.md).

The seven active TP2 configs other than Hemmingway and DeepSeek are **pending 2x re-benchmark**; see [`TP2-LAB.md`](../../TP2-LAB.md) and [`configs/README.md`](../../configs/README.md) for the full status table and provenance rules.
