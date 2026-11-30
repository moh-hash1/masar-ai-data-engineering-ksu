# Lab 02 notes: cost and local scans

Mohammed Alarifi

## Identity
Run date 2026-11-29, commit e5d3d6977e9ae159b2df23e6d41625fd1029131f, Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3.

## What ran
Cost model and benchmark(repetitions=4) cell.

## Cost assumptions (hypothetical TU, not currency)
30 days, 24 available hours, 4 cores, 0.50 TU per core hour, 100 GiB at 0.20 TU per GiB month, 2 work hours and 0.25 startup hours per day, 30 TU monthly scheduling extra, 0 always-on extra.

## Result
- Always-on: 720 h, total 1460 TU.
- Scheduled: 67.5 h, total 185 TU.
- Difference: 1275 TU (about 87.3 percent lower).
- Break-even: 23.25 work hours per day.
- Counterexample: at 23.75 work hours, scheduled is 1490 TU against 1460 TU, so it costs 30 TU more.

## Scan evidence
See ../BENCHMARKS.md. CSV was faster than Delta version 0 in this run.

## Decision and next step
Scheduled compute suits the assumed 2 hour workload. Revisit if work approaches 23.25 hours per day or freshness needs require always-on.

## Query plans (added on Day 2 from the saved Day 1 plans)
Both plans: Scan, Project (cast fare_sar to decimal(12,2)), partial HashAggregate, Exchange SinglePartition, final HashAggregate, under AdaptiveSparkPlan.
- Same in both: ReadSchema is struct<fare_sar:string>, so only fare_sar is requested.
- CSV: Scan csv, Batched false, InMemoryFileIndex.
- Delta v0: Scan parquet, Batched true, PreparedDeltaFileIndex.
- isFinalPlan=false: this is the plan before adaptive execution finished. It does not show bytes read and does not explain the timing difference.
