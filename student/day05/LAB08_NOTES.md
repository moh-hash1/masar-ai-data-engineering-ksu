# Lab 08 | BI, historical features and exports

Run date (UTC): 2026-12-02. Export bd622bdd4a5642afbd5750e6180cb4c6 reads recovered release 048d456405aa4c15a57f10f222b49c0c. The manifest and pinned table versions were verified before the SQL summary and export.

| City proxy | Trips | Fares (SAR) |
|---|---:|---:|
| Z_DAMMAM | 25 | 670.40 |
| Z_JEDDAH | 25 | 625.20 |
| Z_RIYADH | 25 | 585.00 |

Trip-grain reconciliation: 75 trips, SAR 1880.60, 217 distinct GPS events. Counting events per trip before joining prevents a trip fare from appearing once for each event.

| City proxy | Prior completed trips | Mean duration (seconds) |
|---|---:|---:|
| Z_DAMMAM | 8 | 1470.00 |
| Z_JEDDAH | 8 | 1350.00 |
| Z_RIYADH | 8 | 1230.00 |

The cutoff was 2026-06-04T03:05:00Z; the prediction hour starts at 2026-06-04T04:00:00Z. completed_trips_24h uses information available by the cutoff. target_trip_count is a future outcome and would leak information if used as a feature. The three labels carry UNOBSERVED and empty targets in CSV. Zero would mean an observed absence of trips. No model accuracy can be calculated here.

All 16 serving checks passed. All 8 exported CSVs were reopened and their row counts and SHA-256 digests checked against reports/day05_serving_latest.json. Their paths are under reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/. Empty CSV fields in the label target represent NULL. See LAB07_NOTES.md for all eight grains.
