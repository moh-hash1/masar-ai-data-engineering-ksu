# Lab 01 notes: raw feeds into Bronze

Mohammed Alarifi

## Identity
- Run date: 2026-11-29
- Course code commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3

## What ran
Setup, Drive mount, source inspection, business key and Bronze cells of the Day 1 notebook. No cell in this lab was skipped.

## Evidence
- Source rows: 72 trips, 6 drivers, 216 GPS events.
- Bronze after replay: 144 trip receipts, 72 unique trip IDs (batches base_001 and replay_002).
- All Bronze checks were true, including payloads_and_source_hashes_preserved and initial_snapshot_retained.
- Row grain in Bronze trips: one received row per delivery batch, not one business trip.
- This does not prove that fares or other business values are correct.

## Quality risks
1. Observed: 10 of 72 trip rows have city labels in lower case with extra spaces (riyadh 4, jeddah 3, dammam 3).
2. Observed: Bronze CSV columns are all strings, so dates and numbers still need typed parsing and checks.
3. Observed (intentional replay): counting rows gives 144 although there are 72 trips.
4. Hypothetical: a later delivery may contain a trip with an unknown driver (source check found 0 today).
5. Hypothetical (added on Day 2): a later delivery may repeat a trip_id with a different fare. Without a revision rule the wrong version could be kept and totals would change.

## Business key
trip_id: 72 distinct values in 72 source rows. driver_id identifies only 6 drivers, so it cannot identify a trip.

## Rerun and recovery
No repeat-run content comparison was done for this note. Recovery copy: day01_handoff.zip (created by the save cell).

## Decision and next step
Keep both deliveries in Bronze; select one record per trip and standardise city labels in Silver.
