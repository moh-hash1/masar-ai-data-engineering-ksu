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
