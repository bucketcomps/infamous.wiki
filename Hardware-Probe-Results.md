# Hardware Probe Results

Real PS3 consoles running our open-toolchain test programs. Each run records exactly what the Cell CPU returns for instructions whose results the documentation only bounds, plus timing. Raw files are kept on the private `data/hwprobe-results` branch and on Drive.

| Console | Cell | Program | Records | Date |
|---|---|---|---|---|
| CECHL01 (fat) | 65 nm | cell-estimate-dump | 844,920 | 2026-10-03 |
| CECH-2001A (slim, CFW) | 45 nm | cell-hwprobe v1 | ~2.07M across 9 sections | 2026-10-05 |

Probe: https://github.com/bucketcomps/ps3-hwprobe

## What the slim showed (reviewed)

Producer: one agent; every number re-derived independently by a second engine (verdict: ACCEPT).

- **Estimate tables hold across chip revisions.** All **577,616 / 577,616** `vrefp`/`vrsqrtefp` results from the 45 nm slim match the model built from the 65 nm fat, bit for bit, in both NJ modes, including 3,540 inputs the fat never saw.

- **`vexptefp` / `vlogefp`, measured for the first time:** both are **2048-entry, 11-bit piecewise-linear table estimates**, not exact exp2/log2. The tables were fitted on half the records and predicted the other half perfectly (216,370 / 216,370 and 194,353 / 194,353). Worst error: 0.491% relative (exp), 0.00629 absolute (log). Tiny exp results flush to zero; NaN payloads are kept.

- **Scalar estimates:** all 627,792 `fres`/`frsqrte` results match our model. The FPSCR **NI bit always reads back 0** on this console, even after writing 1 (cause, silicon or system software, unknown).

- **Rounding, conversions, multiply-add:** hardware equals exact IEEE with the selected rounding mode in every non-NaN case.

- **Timing:** timebase 79,799,809 Hz; screen refresh 59.933 Hz (not 60), no dropped frames. CPU speed depends heavily on the kind of code: ~1,760 instructions/µs for simple integer chains, ~880 vector, ~340 float chains, ~176 memory-bound.

### Where RPCS3 differs from this console

| Area | Real PS3 | RPCS3 today |
|---|---|---|
| FPSCR rounding mode | honoured by conversions and multiply-add | ignored (the instruction that sets it does nothing) |
| Vector multiply-add NaN | passes the NaN's bit pattern through | replaces it with a generic NaN |
| VCTUXS saturation flag | set only if the truncated value is negative | also set for small negatives like -0.5 |
| vexptefp / vlogefp | table estimate | exact math |
| Single-precision multiply-add | out-of-range operand gives NaN; full NaN payload | computes a number; narrows the payload |
| SPU float math | truncates, extended range | rounds to nearest, host float rules |
| SPU `fi` | measured behaviour | not implemented |
| SPU double ops | denormal inputs flushed, one fixed NaN | host behaviour |

---

Run received 2026-10-05. Whole-file SHA-256 `5f48a4e6…` (confirmed by owner's agent against the console sidecar).

## Sections

| # | What | Result |
|---|---|---|
| 1 | VMX estimates: vrefp, vrsqrtefp, vexptefp, vlogefp (NJ 0/1) | complete, 1399062 records |
| 2 | VMX multiply-add, conversions, rounding, VSCR saturation | complete, 17748 records |
| 3 | Scalar estimates fres, frsqrte (NI 0/1) + FPSCR | complete, 627792 records |
| 4 | FPSCR sticky exception flags | partial, 236 records; Unsafe enabled-exception/trap tests explicitly skipped; no exception handler installed |
| 5 | Float→int conversions (fctiw/fctiwz/fctid/fctidz) | complete, 1336 records |
| 6 | All 8 fused multiply-add forms | complete, 2560 records |
| 7 | SPU floating point on a real SPU thread | complete, 18870 records |
| 8 | Timing: timebase, loop speeds, screen flips | complete, 459 records |
| 9 | Console identity | skipped, 0 records; UNKNOWN: installed public PSL1GHT has no CECH model/firmware-string API; no flash, PSID or IDPS read |

## Timing (section 8)

- Timebase reported by the system: **79800000 Hz**

- 1-second wall check 0: 79800880 ticks in 1000013 µs → **79,799,843 Hz**

- 1-second wall check 1: 79800941 ticks in 1000014 µs → **79,799,824 Hz**

- 1-second wall check 2: 79800879 ticks in 1000014 µs → **79,799,762 Hz**

| loop | iterations | instructions | ticks | instructions per tick | instructions per µs |
|---|---|---|---|---|---|
| 0 (sample 0) | 100000 | 900001 | 43906 | 20.50 | 1636 |
| 0 (sample 1) | 100000 | 900001 | 40016 | 22.49 | 1795 |
| 0 (sample 2) | 100000 | 900001 | 40830 | 22.04 | 1759 |
| 0 (sample 3) | 100000 | 900001 | 40124 | 22.43 | 1790 |
| 0 (sample 4) | 100000 | 900001 | 42171 | 21.34 | 1703 |
| 0 (sample 5) | 100000 | 900001 | 42946 | 20.96 | 1672 |
| 0 (sample 6) | 100000 | 900001 | 40025 | 22.49 | 1794 |
| 0 (sample 7) | 100000 | 900001 | 48498 | 18.56 | 1481 |
| 0 (sample 8) | 100000 | 900001 | 44686 | 20.14 | 1607 |
| 0 (sample 9) | 100000 | 900001 | 40016 | 22.49 | 1795 |
| 0 (sample 10) | 100000 | 900001 | 40011 | 22.49 | 1795 |
| 1 (sample 0) | 100000 | 900001 | 31220 | 28.83 | 2300 |
| 1 (sample 1) | 100000 | 900001 | 30500 | 29.51 | 2355 |
| 1 (sample 2) | 100000 | 900001 | 30114 | 29.89 | 2385 |
| 1 (sample 3) | 100000 | 900001 | 30010 | 29.99 | 2393 |
| 1 (sample 4) | 100000 | 900001 | 30011 | 29.99 | 2393 |
| 1 (sample 5) | 100000 | 900001 | 35057 | 25.67 | 2049 |
| 1 (sample 6) | 100000 | 900001 | 30013 | 29.99 | 2393 |
| 1 (sample 7) | 100000 | 900001 | 40227 | 22.37 | 1785 |
| 1 (sample 8) | 100000 | 900001 | 34148 | 26.36 | 2103 |
| 1 (sample 9) | 100000 | 900001 | 42438 | 21.21 | 1692 |
| 1 (sample 10) | 100000 | 900001 | 44282 | 20.32 | 1622 |
| 2 (sample 0) | 100000 | 900001 | 398595 | 2.26 | 180 |
| 2 (sample 1) | 100000 | 900001 | 422730 | 2.13 | 170 |
| 2 (sample 2) | 100000 | 900001 | 393467 | 2.29 | 183 |
| 2 (sample 3) | 100000 | 900001 | 434577 | 2.07 | 165 |
| 2 (sample 4) | 100000 | 900001 | 394764 | 2.28 | 182 |
| 2 (sample 5) | 100000 | 900001 | 418312 | 2.15 | 172 |
| 2 (sample 6) | 100000 | 900001 | 408384 | 2.20 | 176 |
| 2 (sample 7) | 100000 | 900001 | 387522 | 2.32 | 185 |
| 2 (sample 8) | 100000 | 900001 | 422629 | 2.13 | 170 |
| 2 (sample 9) | 100000 | 900001 | 396882 | 2.27 | 181 |
| 2 (sample 10) | 100000 | 900001 | 426364 | 2.11 | 168 |
| 3 (sample 0) | 100000 | 900001 | 205832 | 4.37 | 349 |
| 3 (sample 1) | 100000 | 900001 | 213391 | 4.22 | 337 |
| 3 (sample 2) | 100000 | 900001 | 205333 | 4.38 | 350 |
| 3 (sample 3) | 100000 | 900001 | 227581 | 3.95 | 316 |
| 3 (sample 4) | 100000 | 900001 | 218881 | 4.11 | 328 |
| 3 (sample 5) | 100000 | 900001 | 209918 | 4.29 | 342 |
| 3 (sample 6) | 100000 | 900001 | 207858 | 4.33 | 346 |
| 3 (sample 7) | 100000 | 900001 | 211408 | 4.26 | 340 |
| 3 (sample 8) | 100000 | 900001 | 207538 | 4.34 | 346 |
| 3 (sample 9) | 100000 | 900001 | 229877 | 3.92 | 312 |
| 3 (sample 10) | 100000 | 900001 | 217080 | 4.15 | 331 |
| 4 (sample 0) | 100000 | 900001 | 80045 | 11.24 | 897 |
| 4 (sample 1) | 100000 | 900001 | 84603 | 10.64 | 849 |
| 4 (sample 2) | 100000 | 900001 | 80164 | 11.23 | 896 |
| 4 (sample 3) | 100000 | 900001 | 80186 | 11.22 | 896 |
| 4 (sample 4) | 100000 | 900001 | 90207 | 9.98 | 796 |
| 4 (sample 5) | 100000 | 900001 | 85448 | 10.53 | 841 |
| 4 (sample 6) | 100000 | 900001 | 83351 | 10.80 | 862 |
| 4 (sample 7) | 100000 | 900001 | 81120 | 11.09 | 885 |
| 4 (sample 8) | 100000 | 900001 | 81932 | 10.98 | 877 |
| 4 (sample 9) | 100000 | 900001 | 112296 | 8.01 | 640 |
| 4 (sample 10) | 100000 | 900001 | 80139 | 11.23 | 896 |
| 5 (sample 0) | 100000 | 550001 | 47570 | 11.56 | 923 |
| 5 (sample 1) | 100000 | 550001 | 47513 | 11.58 | 924 |
| 5 (sample 2) | 100000 | 550001 | 53761 | 10.23 | 816 |
| 5 (sample 3) | 100000 | 550001 | 58605 | 9.38 | 749 |
| 5 (sample 4) | 100000 | 550001 | 47510 | 11.58 | 924 |
| 5 (sample 5) | 100000 | 550001 | 47577 | 11.56 | 923 |
| 5 (sample 6) | 100000 | 550001 | 48063 | 11.44 | 913 |
| 5 (sample 7) | 100000 | 550001 | 48867 | 11.26 | 898 |
| 5 (sample 8) | 100000 | 550001 | 52369 | 10.50 | 838 |
| 5 (sample 9) | 100000 | 550001 | 47512 | 11.58 | 924 |
| 5 (sample 10) | 100000 | 550001 | 47511 | 11.58 | 924 |

**loop_summaries:** [{"loop": 0, "instructions": "900001", "min_ticks": "40011", "median_ticks": "40830", "max_ticks": "48498", "sample_count": "11", "ordered_ticks": true, "min_instructions_per_tick": {"numerator": "900001", "denominator": "48498", "approx": 18.557486906676566}, "median_instructions_per_tick": {"numerator": "900001", "denominator": "40830", "approx": 22.042640215527797}, "max_instructions_per_tick": {"numerator": "900001", "denominator": "40011", "approx": 22.49383919422159}}, {"loop": 1, "instructions": "900001", "min_ticks": "30010", "median_ticks": "31220", "max_ticks": "44282", "sample_count

**flip_samples:** [{"sample": "1", "interval_ticks": "1297546"}, {"sample": "2", "interval_ticks": "1375925"}, {"sample": "3", "interval_ticks": "1303173"}, {"sample": "4", "interval_ticks": "1373828"}, {"sample": "5", "interval_ticks": "1299334"}, {"sample": "6", "interval_ticks": "1293361"}, {"sample": "7", "interval_ticks": "1373558"}, {"sample": "8", "interval_ticks": "1311511"}, {"sample": "9", "interval_ticks": "1381301"}, {"sample": "10", "interval_ticks": "1292550"}, {"sample": "11", "interval_ticks": "1299885"}, {"sample": "12", "interval_ticks": "1400271"}, {"sample": "13", "interval_ticks": "1292067"

**flip_summaries:** [{"scope": "flip completion polling, NOT vblank interrupt timestamps", "sample_count": "240", "sum_ticks": "319553904", "min_ticks": "1291720", "max_ticks": "1406166", "poll_sleep_microseconds": "1000", "mean_ticks": {"numerator": "319553904", "denominator": "240", "approx": 1331474.6}, "spread_ticks": "114446"}]

**spu_loop_samples:** [{"loop": 0, "workload": "dependent integer adds", "repeat": 0, "iterations": "100000", "instructions": "1000000", "decrementer_ticks": "90002", "instructions_per_decrementer_tick": {"numerator": "1000000", "denominator": "90002", "approx": 11.11086420301771}}, {"loop": 1, "workload": "mixed integer operations", "repeat": 0, "iterations": "100000", "instructions": "1000000", "decrementer_ticks": "75001", "instructions_per_decrementer_tick": {"numerator": "1000000", "denominator": "75001", "approx": 13.333155557925894}}, {"loop": 2, "workload": "SPU local-store loads/stores (NOT L1 cache)", "re

**spu_loop_summaries:** [{"loop": 0, "workload": "dependent integer adds", "iterations": "100000", "instructions": "1000000", "sample_count": "9", "min_decrementer_ticks": "90001", "median_decrementer_ticks": "90001", "max_decrementer_ticks": "90002", "ordered_ticks": true, "min_instructions_per_decrementer_tick": {"numerator": "1000000", "denominator": "90002", "approx": 11.11086420301771}, "median_instructions_per_decrementer_tick": {"numerator": "1000000", "denominator": "90001", "approx": 11.110987655692714}, "max_instructions_per_decrementer_tick": {"numerator": "1000000", "denominator": "90001", "approx": 11.11

## Next

A full comparison (every record vs our 65 nm model, vs exact IEEE, vs RPCS3) is running; results land in ANALYSIS.md in this folder.

CSV exports of every section are in `csv/`.
