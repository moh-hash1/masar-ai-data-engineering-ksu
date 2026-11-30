# Day 2: Lab 03 evidence notes (Silver and dbt)

Mohammed Alarifi

## Identity
- Lab 03. Run date: 2026-11-30
- Course code commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8, dbt-spark 1.9.1
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- PySpark Silver run_id: 326c5bb43e5a4aed9ddbd27e05b8396e

## What ran
- Day 2 notebook: setup, Lab 03a staging, Lab 03b incremental Silver, my PySpark reconciliation, and the dbt cell. No lab cell was skipped.
- Input: the Day 1 handoff restored into a separate workspace.

## Evidence and interpretation
Grain: Bronze = one received row per delivery batch. Silver = one current row per trip_id.

### Lab 03a staging
- Rows: stg_trips 144, stg_drivers 6, stg_gps 216.
- True checks: counts_verified, typed_values_match_source_oracle, drivers_unique_and_join_safe, gps_valid, delta_readback.

### Five PySpark Silver scenarios
| Scenario | Bronze trip receipts | Silver trips | Fare SAR | Silver Delta version | Business digest |
|---|---|---|---|---|---|
| Base (base + replay batches) | 144 | 72 | 1794.60 | 0 | 436a9e8c |
| Transform rerun, same input | 144 | 72 | 1794.60 | 0 | 436a9e8c |
| Late batch | 147 | 75 | 1875.60 | 1 | 0d16e279 |
| Retry of the same late batch | 147 | 75 | 1875.60 | 1 | 0d16e279 |
| Late rows redelivered as a new batch | 150 | 75 | 1875.60 | 1 | 0d16e279 |

The PySpark stage report stores rows, version and digest, not a total per stage. 1875.60 is in the final report and my query. 1794.60 is the sum of the dbt base snapshot, whose digest prefix equals that of the first two scenarios.
All checks true: all_scenarios_match_independent_oracle, business_keys_unique, replay_preserves_business_content, late_rows_retained, actual_delta_files.

### Late rows
- SYN_LATE001, Riyadh, 25.00 SAR, local trip date 2026-06-01 (start 2026-06-01T20:55:00Z)
- SYN_LATE002, Jeddah, 27.00 SAR, local trip date 2026-06-01 (start 2026-06-01T20:55:00Z)
- SYN_LATE003, Dammam, 29.00 SAR, local trip date 2026-06-01 (start 2026-06-01T20:55:00Z)
- They add 81.00 SAR: 1794.60 + 81.00 = 1875.60. They arrived late but keep their June event date.

### My PySpark reconciliation
Key chosen: trip_id. countDistinct(trip_id) = 75 and sum(fare_sar) = 1875.60 on the Silver Delta table.

### dbt model connections
- int_trip_candidates <- ref(stg_drivers), ref(stg_trips)
- mart_city_daily <- ref(silver_trips)
- silver_trips <- ref(int_trip_candidates)
- stg_drivers <- source(drivers)
- stg_gps <- source(gps_events)
- stg_trips <- source(trips)

source() points to a declared Bronze table. ref() points to another model, so dbt builds them in dependency order.

### Incremental rule
- silver_trips: incremental, merge strategy, unique_key trip_id.
- int_trip_candidates keeps one row per trip_id: highest source_revision, then latest _ingested_at, then source hash and batch id.
- Incremental runs look back 3 days on _ingested_at (not event date) and pass only a new trip_id or a higher source_revision.

### dbt tests, freshness and docs
- Status PASSED_DBT_NATIVE; report outputs/dbt_validation_578ad9h6/reports/dbt_attempt.json.
- In each of the 4 phases: staging 3 models succeeded; gate 13 tests passed; freshness 3 sources passed; build 6 models succeeded and 23 tests passed; 0 warnings.
- The 23 tests: 7 SQL assertions, 12 not_null and 4 unique.
- Freshness on _ingested_at: warn after 24 h, error after 48 h.
- Documentation: 6 models and 3 sources (native DESCRIBE TABLE EXTENDED).

## Rerun and recovery
Content equality is judged by the business digest and totals, not by timestamps or version numbers.

| dbt phase | Silver rows | Fare SAR | Delta version | Business digest |
|---|---|---|---|---|
| base | 72 | 1794.60 | 3 | 436a9e8c |
| rerun | 72 | 1794.60 | 6 | 436a9e8c |
| late | 75 | 1875.60 | 10 | 0d16e279 |
| late_replay | 75 | 1875.60 | 13 | 0d16e279 |

- PySpark: retry and redelivery added no new Silver version (stays 1). Redelivery raised Bronze receipts from 147 to 150; Silver stayed 75.
- dbt: the Delta version rose between phases while the digest stayed equal for base/rerun and for late/late_replay.

## Decision and next step
- Keep every receipt in Bronze and one row per trip_id in Silver.
- Observed limitation: in the base phase the sources were about 21.6 h old, close to the 24 h warn threshold. The restored data would soon warn without a new delivery.
- Not proven: concurrent writers (single-writer teaching scope), large data or production behaviour.
- Next: build on Silver for Gold.

## Daily question
See REFLECTION.md in this folder.
