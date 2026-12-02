# Day 4: Lab 05 evidence notes (messages, events and checkpoints)

Mohammed Alarifi and Khaled Alrumayzan

## Identity
- Lab 05. Run date: 2026-12-02
- Course code commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f
- Environment: Google Colab CPU, runtime 2026.07, Python 3.12.13, Java 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, Great Expectations 1.7.0, local Kafka broker 4.0.2 on 127.0.0.1:9092 (loopback only)
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Stream run_id: 55e7e722f0e74d5faf0c7f152a7ee0dc

## What ran
- Day 4 notebook: setup on the 2026.07 runtime, restore of the Day 3 handoff from Drive into a separate workspace, start_kafka (STARTED_HEALTHY_LOCAL_BROKER), then Lab 05 (run_stream_lab). No lab cell was skipped.
- Inputs from data/masar-small-v1: gps.ndjson (36720 bytes, SHA-256 5f9c4c39558681d3cec62189721e95526d7c61f757851a9ef1e2d8c1fc2af288), gps_replay.ndjson (340 bytes, SHA-256 0a1cfa80c4aaf6f48beb08a97677f50da670f71b9e592c0a9a02431a31f65a89) and gps_late.ndjson (172 bytes, SHA-256 511de48578a8caf7ce5613c150ca052a069bbadd1e4ea444cc6cc5136ffa1d91).
- One Kafka topic and one checkpoint were used for four phases: base, restart, replay, late.

## Evidence and interpretation
Report: outputs/day01_bronze_crm1qttr/reports/day04_stream_latest.json. Final metrics: outputs/day04_metrics.json.
Grain: a transport receipt is one Kafka message that was received; a business event is one distinct event_id.
Topic: masar-day04-55e7e722f0e74d5faf0c7f152a7ee0dc, 2 partitions (0 and 1). Raw Delta: mini_lakehouse/bronze/gps_stream/55e7e722f0e74d5faf0c7f152a7ee0dc. Unique event snapshot: mini_lakehouse/silver/gps_events_day04/55e7e722f0e74d5faf0c7f152a7ee0dc. Checkpoint: checkpoints/day04/gps_55e7e722f0e74d5faf0c7f152a7ee0dc.

| Phase | Transport rows | Unique event_ids | Partition end offsets (0 / 1) | Query run id | Business digest |
|---|---|---|---|---|---|
| base | 216 | 216 | 108 / 108 | 604a8f0f | e28fad43 |
| restart | 216 | 216 | 108 / 108 | e541d7b6 | e28fad43 |
| replay | 218 | 216 | 110 / 108 | ac011fd5 | e28fad43 |
| late | 219 | 217 | 111 / 108 | 2d248171 | 9ef81690 |

- Receipts versus events: 219 receipts but 217 distinct events. The replay phase added 2 messages (partition 0 offset 108 to 110) whose event_ids were already stored, so receipts went 216 to 218 and distinct events stayed 216. The late phase added 1 message with a new event_id (110 to 111), so both counts grew (219 and 217).
- Event identity: I used event_id. The Delta table read back 217 distinct event_id values.
- Checkpoint: the streaming query id was the same in all four phases (3067f245-d62a-4d7a-a580-6a836274fcf2) and the checkpoint folder was the same; every restart got a new run id. The restart phase read no new message: rows stayed 216 and offsets stayed 108 / 108.
- Producer and consumer offsets reconciled; the raw table kept the source JSON text; every event links to a trusted trip; the late event was retained.
- Event time (event_ts inside the JSON) is separate from arrival time (Kafka and ingestion timestamps). I use event_ts for the business time and the arrival time to explain delay.
- Business digest stayed the same through base, restart and replay, and changed only when the late event was added.
- Checks, all true: actual_checkpoint_files_present, all_events_link_to_trusted_trips, checkpoint_same_for_all_phases, event_content_matches_source, late_event_retained, phase_event_counts, phase_transport_counts, producer_consumer_offsets_reconcile, restart_new_execution_ids, restart_same_query_identity, source_json_text_preserved, transport_keys_always_unique, unique_events_delta_readback.
- Not proven: crash recovery stress, broker failover, distributed deployment, watermark execution.

## Rerun and recovery
- The restart phase is the rerun test: same checkpoint, same topic, no duplicated rows.
- The broker data volume is not part of the daily ZIP. If the runtime is deleted, a new Day 4 experiment must start from the Day 3 handoff; an old checkpoint must not be attached to a new empty topic.
- Setup note: the first setup attempt stopped because Colab used Python 3.13; I switched the runtime version to 2026.07 (Python 3.12.13) and ran setup again. The Drive restore needed a second run because the Drive permission was not granted in time the first time.
- The broker was stopped at the end of Lab 06 (stop_kafka, status STOP_REQUESTED).

## Monitoring observation
- Signal 1: transport receipts against distinct events (219 against 217). If receipts grow while distinct events do not, messages are being replayed or duplicated.
- Signal 2: offsets behind latest in the stream progress (maxOffsetsBehindLatest 72, then 36 in the first two batches of the base phase). It shows how far the consumer is behind the broker.
- Incident-style note: run 55e7e722f0e74d5faf0c7f152a7ee0dc, source gps.ndjson plus replay and late files, last successful phase late, observed 219 receipts and 217 events, expected 219 and 217, issue type none (the 2 extra receipts are the planned replay).

## Decision and next step
Count business totals by distinct event_id, not by receipts. Keep the same checkpoint for every restart of the same query. Next: Lab 06, the quality gate on the trips.
