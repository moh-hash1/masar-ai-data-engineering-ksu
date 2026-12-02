# Day 4: Lab 06 evidence notes (reject, quarantine and revalidate)

Mohammed Alarifi and Khaled Alrumayzan

## Identity
- Lab 06. Run date: 2026-12-02
- Course code commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, Great Expectations 1.7.0, local Kafka broker 4.0.2 on 127.0.0.1:9092 (loopback only)
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Quality run_id: 6c367a58559f4827ae947146de890d42

## What ran
- Day 4 notebook: Lab 06 (run_quality_lab) on the corrected Day 3 Silver (75 trips), after Lab 05 in the same session. No lab cell was skipped.
- Policy file: config/day04_policy.json. Candidate table: mini_lakehouse/staging/day04_quality/6c367a58559f4827ae947146de890d42.

## Evidence and interpretation
Report: outputs/day01_bronze_crm1qttr/reports/day04_quality_latest.json. GX files and data docs: reports/day04_quality/6c367a58559f4827ae947146de890d42. Final metrics: outputs/day04_metrics.json.
Grain: one row is one trip candidate; the approved table keeps one current row per trip_id.
Counts: candidate_rows 82, quarantined_rows 7, approved_rows 75, total_fare_sar 1880.60.

### Great Expectations results (GX 1.7.0)
| Phase | Rows | Success |
|---|---|---|
| trusted (corrected Day 3 Silver) | 75 | yes |
| mixed candidate (75 trusted + 7 defective) | 82 | no (expected) |
| rechecked (new candidate with the 75 trusted rows) | 75 | yes |

### Quarantined rows and reasons
| Candidate row | trip_id | Reason code | What was wrong |
|---|---|---|---|
| 1 | (empty) | MISSING_TRIP_ID | no trip_id |
| 2 | SYN_BAD002 | INVALID_FARE | fare outside the allowed range |
| 3 | SYN_BAD003 | UNKNOWN_DRIVER | driver_id SYN_D999 is not in the drivers file |
| 4 | SYN_BAD004 | INVALID_TIMESTAMP | timestamp not valid |
| 5 | SYN_BAD005 | INVALID_DURATION | duration not valid |
| 6 | SYN_BAD006 | INVALID_DISTANCE | distance_km 0.00 |
| 7 | SYN_BAD007 | INVALID_CITY | city is null |

- The policy rejects the whole mixed candidate even though 75 of its 82 rows are valid (mixed_candidate_fails_gx and failed_candidate_not_promoted are true). The failed candidate was kept for diagnosis and never promoted.
- Rejected-row rate: 7 / 82 x 100 = 8.54%. I count rejected rows, not failed expectations or reason labels.
- The approved 75 rows are the separately validated candidate. Its business digest (1321d375) equals the corrected Day 3 Silver digest (1321d375) and its fare total 1880.60 equals the Day 3 corrected total, so the content is the same. The source Silver was not touched (source_silver_untouched true).
- Scenario freshness (fixed teaching clock 2026-06-04T03:04:00Z): delivery age 240 s against a limit of 300 s (PASS); latest source event age 33540 s against 43200 s (PASS). These are teaching calculations, not live broker lag.
- Distribution: Dammam, Jeddah and Riyadh have 25 trips each in the baseline and in the approved snapshot; total variation distance 0.0 against the 0.10 threshold (PASS). It is a fixture comparison, not a significance test.
- Checks, all true: approved_readback_same_business_contents, data_docs_exist_for_all_three_cases, failed_candidate_not_promoted, mixed_candidate_fails_gx, native_mixed_counts, native_reasons_match_reference, quarantine_delta_readback, source_silver_untouched, trusted_and_rechecked_pass_gx.
- Not proven: production-scale quality performance, permissions enforcement, legal compliance certification.

### Quality rule I chose, one rejected record, and its signal
- Rule: every trip must have a trip_id (MISSING_TRIP_ID).
- Rejected record: candidate row 1 has no trip_id. Without it the row cannot be matched to a trip or corrected by a later revision, and it would break the one-row-per-trip_id grain, so it cannot be approved.
- Monitoring signal that would reveal it: the quarantined-row count and rate by reason code (7 of 82, 8.54%). A rise in MISSING_TRIP_ID would point to the source or the producer.

## Rerun and recovery
- Recovery path: reject the complete 82-row candidate, quarantine the 7 invalid rows with reasons, build a new 75-row candidate, validate it again (rechecked: success), and approve only after its checks pass.
- Nothing was deleted to hide the failure: the failed candidate, the quarantine table and the GX data docs are kept.
- Incident-style note: run 6c367a58559f4827ae947146de890d42, source corrected Day 3 Silver, last successful phase rechecked, observed 7 rejected rows and expected 0, rule set in config/day04_policy.json, issue type data plus a policy decision (candidate rejected).

## Decision and next step
Only the newly validated 75-trip snapshot (mini_lakehouse/silver/validated_day04/6c367a58559f4827ae947146de890d42) may be used downstream and is the Day 5 input. The quarantine table stays for diagnosis. A change to a quality rule would be reviewed by the data owner and the data steward. Next: Day 5 project README and final submission.
