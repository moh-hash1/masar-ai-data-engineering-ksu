# Benchmark evidence (Day 1)


## Measurement contract
- Input: the same 72 trips as CSV and as Delta version 0.
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3.
- One warm-up per variant, 4 timed repeats, balanced order, no explicit Spark cache. OS, JVM and metadata caches not controlled.
- Timed: query planning, Spark action and collect.
- Equal result: 72 rows, 72 non-null fares, fare total 1794.60.

## Observed seconds
| Variant | Median | Min | Max |
|---|---|---|---|
| CSV | 0.204 | 0.173 | 0.208 |
| Delta v0 | 1.386 | 1.329 | 1.490 |

## Limits
CSV was faster here. A tiny local sample cannot show cloud cost, production scale or a general speed ranking.

## Cost comparison (separate from the timings above)
Hypothetical TU model, not currency and not measured. Assumptions: 30 days, 24 available hours, 4 cores, 0.50 TU per core hour, 100 GiB at 0.20 TU per GiB month, 2 work hours and 0.25 startup hours per day, 30 TU monthly scheduling extra, 0 always-on extra.

| Option | Compute hours | Total TU |
|---|---|---|
| Always-on | 720 | 1460 |
| Scheduled | 67.5 | 185 |

Scheduled is 1275 TU lower (about 87.3 percent). Break-even: 23.25 work hours per day. At 23.75 hours scheduled costs 1490 TU against 1460.
