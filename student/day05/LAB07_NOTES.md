# Lab 07 | Release integration and recovery

Run date (UTC): 2026-12-02. Environment: Google Colab CPU. The preceding Day 4 handoff was restored into a separate workspace. Source manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.

## Inputs and dependency order

Bronze receipts were conformed in Silver. Day 3 corrected the fare, and Day 4 separated approved trips from the failed candidate and quarantine. This build pinned 75 trips at mini_lakehouse/silver/validated_day04/6c367a58559f4827ae947146de890d42 (Delta version 0) and 217 events at mini_lakehouse/silver/gps_events_day04/55e7e722f0e74d5faf0c7f152a7ee0dc (version 0). Events were aggregated to trip grain before joining fares.

## Release evidence

The first complete release was 106b4efa42e840689fbdce88cca650f0. Candidate 961b74c1caf34e93b8425025fa51887f stopped after writing gold.zone_hourly_demand. Its report recorded InjectedFailure, no completed manifest and an unchanged previous pointer. The previous release remained readable. The recovered release 048d456405aa4c15a57f10f222b49c0c received a different ID and all eight logical content hashes matched the first release. The pointer selects one complete local release. The Delta transaction boundary is an individual table.

| Product | One row per | Rows read back |
|---|---|---:|
| gold.zone_hourly_demand | city proxy and observed UTC start hour | 75 |
| gold.driver_daily | driver and local trip-start date | 18 |
| bi.dim_zone | city proxy | 3 |
| bi.dim_driver | driver | 6 |
| bi.dim_date | observed local date | 3 |
| bi.fact_trips | trip ID | 75 |
| ai.zone_hourly_features | city, decision cutoff and prediction hour | 3 |
| ai.zone_hourly_labels | city and prediction hour | 3 |

Evidence in the handoff: reports/day05_recovery.json, reports/day05_failures/961b74c1caf34e93b8425025fa51887f.json, reports/day05_gold_latest.json and mini_lakehouse/serving_releases/048d456405aa4c15a57f10f222b49c0c/release.json. All 4 recovery checks passed. This exercise used one Spark session and did not simulate a machine crash.
