# Day 3: Lab 04 evidence notes (Delta reliability and corrections)

Mohammed Alarifi and Khaled Alrumayzan

## Identity
- Lab 04. Run date: 2026-12-01
- Course code commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Lab 04a run_id: 465078b570254df39118e7b9f62ee84a
- Lab 04b run_id: 23852887d1184e3398a6173a7f044c5e

## What ran
- Day 3 notebook: setup, restore of the Day 2 handoff from Drive into a separate workspace, Lab 04a (transactions) and Lab 04b (maintenance). No lab cell was skipped.
- Inputs: correction.csv, schema_change.csv and quality_cases.csv. Revision 2 for the correction comes from the lab scenario; it is not a column in correction.csv.

## Evidence and interpretation
Reports are in outputs/day01_bronze_crm1qttr/reports/: day03_transactions.json and day03_maintenance_latest.json. Final metrics: outputs/day03_metrics.json.
Grain: one current row per trip_id in Silver.

### Correction, replay and stale delivery (trusted Silver)
| Step | Delta version | MERGE source rows | Updated | Inserted | Rows | Business digest |
|---|---|---|---|---|---|---|
| Before (Day 2 Silver) | 1 | - | - | - | 75 | 0d16e279 |
| Correction, revision 2 | 2 | 1 | 1 | 0 | 75 | 1321d375 |
| Replay of revision 2 | 3 | 1 | 0 | 0 | 75 | 1321d375 |
| Stale redelivery (the version 1 rows) | 4 | 75 | 0 | 0 | 75 | 1321d375 |

- SYN_T0001 fare: SAR 18.00 to SAR 23.00, source_revision 1 to 2.
- Total fare: SAR 1875.60 before, SAR 1880.60 after (silver_trips 75).
- The corrected table matched the independent source calculation.

### Same-revision conflict
Revision 2 of the same trip with fare 24.00 was rejected before the MERGE, and the table state did not change (check same_revision_conflict_rejected). This is a pipeline rule, not a Delta constraint.

### source_revision and Delta version
- source_revision belongs to one business record: which version of the trip the source approved.
- Delta version belongs to the table: it counts commits. Replay and stale delivery created versions 3 and 4 while the business digest stayed 1321d375 and the fare stayed 23.00.
- A correction updates an existing trip_id only when its source_revision is higher than the stored one. Missing trip_id: insert. Same revision and same payload: keep. Lower revision: ignore. Same revision and different payload: stop before MERGE.

### Earlier version read
versionAsOf 1 still returned the rows from before the correction (past_version_read 1).

## Rerun and recovery

### Recovery record: rejected write (constrained copy)
- Attempted change: one append holding a valid probe row (SYN_VALID_PROBE) and SYN_BAD002 with fare -5.00, to a copy at table version 2 with constraints fare_nonnegative and trip_id_present.
- Observed result: DELTA_VIOLATE_CONSTRAINT_WITH_VALUES on fare_nonnegative.
- Recovery evidence: 75 rows, version 2 and the same digest before and after, so the valid row was not committed either.
- Scope: one writer, local Colab storage.

### DELETE and RESTORE (separate copy)
| Delta version | Operation | Rows | Business digest |
|---|---|---|---|
| 0 | WRITE | 75 | 1321d375 |
| 1 | DELETE SYN_T0001 | 74 | 69ba5ff6 |
| 2 | RESTORE to version 0 | 75 | 1321d375 |

RESTORE added a new commit; the earlier history stayed.

### Schema evolution (separate copy)
- The copy left out SYN_T0002 (74 rows). Appending it with the extra column surcharge_sar was rejected as a schema mismatch and the copy did not change.
- The same append with mergeSchema true gave 75 rows: 74 null surcharges and one 2.00.

### OPTIMIZE (separate copy)
Files 4 to 1, bytes 28486 to 12739, business values unchanged. Speed was not measured, so no speed gain is claimed.

### VACUUM
Dry run only, RETAIN 168 HOURS: no candidate files, 0 files deleted.

### Trusted Silver after maintenance
75 rows, version 4, digest 1321d375. Content equality is judged by rows, values and digest, not by version numbers or timestamps. The labs were not run a second time in this session.

## Decision and next step
- Apply corrections only through the revision-aware MERGE, test destructive operations on copies, and keep the 168-hour retention.
- Not proven: concurrent writers, multi-table ACID, crash durability, cloud deployment, actual deletion of expired files by VACUUM, performance gain.
- Next: Day 4.
