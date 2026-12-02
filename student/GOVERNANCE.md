# Governance evidence

Mohammed Alarifi and Khaled Alrumayzan

Purpose: learn ingestion, quality, traceability and controlled downstream use with the supplied synthetic dataset.

## Dataset and ownership
- Dataset: the course-supplied synthetic trip and GPS dataset (data/masar-small-v1), manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3. It contains no real customer trips, phone numbers, identity numbers or GPS traces.
- Permitted use: learning exercise through submission and the organizer's review.
- Roles (one learner documents all four): data owner approves purpose and permitted access; operator investigates failed runs; data steward explains quality rules and defects; consumer selects approved snapshots. Played by Mohammed Alarifi, with Khaled Alrumayzan as teammate.
- Decision: keep the failed 82-row candidate for diagnosis and allow downstream use only of the newly validated 75-trip snapshot. In a real implementation the data owner and the data steward would review a rule change.

## Lineage and access
Events: gps.ndjson (SHA-256 5f9c4c39558681d3cec62189721e95526d7c61f757851a9ef1e2d8c1fc2af288), gps_replay.ndjson (0a1cfa80c4aaf6f48beb08a97677f50da670f71b9e592c0a9a02431a31f65a89) and gps_late.ndjson (511de48578a8caf7ce5613c150ca052a069bbadd1e4ea444cc6cc5136ffa1d91) go to Kafka topic masar-day04-55e7e722f0e74d5faf0c7f152a7ee0dc (partitions 0 and 1, final offsets 111 and 108, producer and consumer offsets reconciled), then to raw Delta mini_lakehouse/bronze/gps_stream/55e7e722f0e74d5faf0c7f152a7ee0dc with checkpoint checkpoints/day04/gps_55e7e722f0e74d5faf0c7f152a7ee0dc, then to the unique event snapshot mini_lakehouse/silver/gps_events_day04/55e7e722f0e74d5faf0c7f152a7ee0dc (217 events). Report: reports/day04_stream_latest.json.
Trips: corrected Day 3 Silver (75 rows) goes to the isolated candidate mini_lakehouse/staging/day04_quality/6c367a58559f4827ae947146de890d42 (82 rows), then to the quality policy config/day04_policy.json and the GX results, then to quarantine mini_lakehouse/quarantine/day04/6c367a58559f4827ae947146de890d42 (7 rows with reasons) and the separately revalidated snapshot mini_lakehouse/silver/validated_day04/6c367a58559f4827ae947146de890d42 (75 rows), which is the selected Day 5 input. Report: reports/day04_quality_latest.json.
Access by layer: Bronze and Silver keep the raw identifiers (trip_id, driver_id) and are for the operator and steward; BI outputs should read only the approved snapshot.
- Implemented in this lab: loopback-only broker port, fixed synthetic inputs, separate run paths per run id, validation checks, quarantine and preserved reports.
- Design proposals, not implemented here: user authentication, TLS, multi-user permissions and row-level access policies. A folder name or a successful GX report does not enforce them. The local broker is unauthenticated and no credentials are stored in the repository.

## Quality and retention
- Quality evidence: reports/day04_quality_latest.json. GX trusted 75 rows success, mixed 82 rows failed, rechecked 75 rows success. Seven rows were quarantined (MISSING_TRIP_ID, INVALID_FARE, UNKNOWN_DRIVER, INVALID_TIMESTAMP, INVALID_DURATION, INVALID_DISTANCE, INVALID_CITY).
- Retention: learning evidence is kept through submission and review. The broker 168-hour setting is an exercise configuration, not an organizational or statutory retention period. Kafka log retention and Delta version retention are different mechanisms. Volumes and checkpoints are not deleted to hide a failure. The daily ZIP carries Delta tables, reports, GX files and Spark checkpoints, but not the broker data volume.
- Erasure and its limits: in Delta, a DELETE removes rows from the current version, but older files stay readable until VACUUM removes them after the retention period (Day 3 ran VACUUM only as a dry run). Kafka messages leave only through log retention.
- Before real data is used, check the organization's privacy, access and retention rules and the official SDAIA references (S10 to S12). This exercise is not legal advice or a compliance certificate.
