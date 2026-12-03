# Masar Mini-Lakehouse

We built a five-day lakehouse in Google Colab for a small synthetic trip and GPS dataset. We keep the original deliveries, apply late trips and fare corrections once, and release approved data for reporting and decision-time features. A reviewer can trace the final fare total back to the trip records and inspect the rejected data alongside the approved release.

**Authors** · Mohammed Alarifi and Khaled Alrumayzan · King Saud University cohort

[![Day 1 in Colab](https://img.shields.io/badge/Colab-Day%201-F9AB00?logo=googlecolab)](https://colab.research.google.com/github/moh-hash1/masar-ai-data-engineering-ksu/blob/main/day01/STUDENT.ipynb)
[![Day 2 in Colab](https://img.shields.io/badge/Colab-Day%202-F9AB00?logo=googlecolab)](https://colab.research.google.com/github/moh-hash1/masar-ai-data-engineering-ksu/blob/main/day02/STUDENT.ipynb)
[![Day 3 in Colab](https://img.shields.io/badge/Colab-Day%203-F9AB00?logo=googlecolab)](https://colab.research.google.com/github/moh-hash1/masar-ai-data-engineering-ksu/blob/main/day03/STUDENT.ipynb)
[![Day 4 in Colab](https://img.shields.io/badge/Colab-Day%204-F9AB00?logo=googlecolab)](https://colab.research.google.com/github/moh-hash1/masar-ai-data-engineering-ksu/blob/main/day04/STUDENT.ipynb)
[![Day 5 in Colab](https://img.shields.io/badge/Colab-Day%205-F9AB00?logo=googlecolab)](https://colab.research.google.com/github/moh-hash1/masar-ai-data-engineering-ksu/blob/main/day05/STUDENT.ipynb)

## Key numbers

| Day | Recorded result | Evidence |
|---|---|---|
| 1 · Bronze | 144 trip receipts for 72 business trips after replay | [Bronze report](results/day01/day01_bronze_crm1qttr/reports/bronze.json) |
| 2 · Silver | Three late trips brought the total to 75 trips and SAR 1875.60. Redelivery preserved both totals. | [Silver report](results/day02/day01_bronze_crm1qttr/reports/day02_silver.json) |
| 3 · Correction | One fare changed from SAR 18.00 to SAR 23.00. The 75 trips then totaled SAR 1880.60. | [Correction record](day03/LAB04_NOTES.md) |
| 4 · Events and quality | 219 GPS receipts represented 217 distinct events. The 82-row trip candidate failed. We quarantined 7 rows and approved a separately checked set of 75. | [Stream report](results/day04/day01_bronze_crm1qttr/reports/day04_stream_latest.json) · [Quality report](results/day04/day01_bronze_crm1qttr/reports/day04_quality_latest.json) |
| 5 · Release | 8 products reconciled to 75 trips, SAR 1880.60 and 217 events. We exported 3 feature rows and 3 labels with status `UNOBSERVED`. | [Day 5 metrics](results/day05/day05_metrics.json) · [Serving report](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json) |

![Rows from delivery receipts to approved trips: 144 receipts, 72 distinct trips, 75 after late arrivals, an 82-row candidate that failed, 7 quarantined rows, 75 approved trips and 75 BI fact rows](figures/rows_through_pipeline.png)

## Course credit

Developed as part of Modern Data Engineering for AI Systems (SDA-DSC-214), using course materials by Meaad Al-Marri. SDAIA Academy: https://github.com/SDAIAAcademy. #SDAIAAcademy

[KSU course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar repository](https://github.com/almiyead-rgb/masar-modern-data-engineering)

## Business problem

A trip can arrive twice, arrive after its service date, or receive a fare correction after reporting. Counting receipts as trips inflates revenue. Joining a fare directly to every GPS event repeats that fare. For historical features, using a trip that became available after the decision would leak future information.

We deliver city-hour demand and driver-day summaries, a trip-level BI fact with three dimensions, and separate feature and label exports. Finance can reconcile fares by city, operations can count trips and GPS events at their own grains, and a feature consumer can see which information was available at the cutoff. Defective trip candidates stay available for investigation.

## Architecture

```mermaid
flowchart TD
    T["Trip and driver files"] --> B["Bronze receipts"]
    B --> S["Typed staging and Silver"]
    B --> D["dbt staging, Silver and tests"]
    S --> C["Revision-aware Delta corrections"]
    C --> Q["Great Expectations trip gate"]
    Q -->|Fail| X["Retained failed candidate"]
    X --> I["Quarantine invalid rows"]
    X --> R["Recheck eligible rows"]
    R -->|Pass| A["Approved trip snapshot"]
    G["GPS base, replay and late files"] --> K["Local Kafka and Spark"]
    K --> E["Bronze GPS receipts"]
    E --> U["Distinct Silver events"]
    A --> P["Gold release build"]
    U --> P
    P --> BI["BI facts and dimensions"]
    P --> F["Historical features and labels"]
    BI --> O["CSV exports"]
    F --> O
```

The dbt build checked the Silver logic independently. The correction ran on the PySpark Silver table. On Day 4 the trip gate checked corrected trips, while Kafka carried GPS messages. We brought the two paths together in Gold after counting events per trip. [Silver and dbt](day02/LAB03_NOTES.md) · [Release inputs](day05/LAB07_NOTES.md)

| Storage design | Consequence for this workload |
|---|---|
| Overwrite a CSV | Replacing the current file loses the earlier delivery unless we retain a separate copy. |
| Warehouse | Governed analytical tables suit fare reporting. We would still need a way to retain and inspect the original deliveries. |
| Data lake | Files retain the incoming CSV and GPS payloads. A collection of raw files alone leaves revision rules and snapshot selection to the reader. |
| Lakehouse | Delta keeps table history on file storage. We can read an earlier version, apply a correction and identify which version a consumer used. |

Spark ran on a Colab CPU runtime. Active Delta tables, transaction logs and Spark checkpoints lived on the runtime's local disk. We retain the full daily handoffs in the **Masar_Project** Drive folder for recovery and review. GitHub holds the notebooks, notes and small reports. [Architecture decision](DECISIONS.md) · [Setup guide](../docs/SETUP.md)

| Monthly cost model | Compute hours | Compute TU | Storage TU | Scheduling TU | Total TU |
|---|---:|---:|---:|---:|---:|
| Always on | 720 | 1440 | 20 | 0 | 1460 |
| Scheduled | 67.5 | 135 | 20 | 30 | 185 |

We modeled 30 days, 4 cores at 0.50 TU per core-hour and 100 GiB at 0.20 TU per GiB-month. Scheduling 2 work hours plus 0.25 startup hours per day saves 1275 hypothetical TU (87.3%). The options break even at 23.25 work hours per day. TU are illustrative units. In a separate **measured** scan, CSV and Delta v0 both returned 72 trips and SAR 1794.60. Median times over four repeats were 0.204 s for CSV and 1.386 s for Delta. Cache effects and the small local input limit the comparison. [Benchmark and assumptions](BENCHMARKS.md)

![Monthly cost model: always-on compute totals 1460 TU and scheduled compute totals 185 TU, a saving of 1275 TU](figures/cost_model.png)

## Technical pipeline

1. **Lab 01 · Receive raw data.** We inspected trips, drivers and GPS events, loaded Bronze and replayed the trip delivery with batch and source metadata. [Lab 01](day01/LAB01_NOTES.md)
2. **Lab 02 · Compare execution options.** We timed an equivalent fare query on CSV and Delta v0, then compared scheduled and always-on compute under explicit assumptions. [Lab 02](day01/LAB02_NOTES.md)
3. **Lab 03 · Build Silver.** We typed the staged data, resolved one current record per trip, processed late arrivals and compared replay behavior in PySpark and native dbt. [Lab 03](day02/LAB03_NOTES.md)
4. **Lab 04 · Correct a fare.** We applied an approved revision with Delta MERGE, replayed it, read the earlier version and tested constraint rejection, restore and maintenance on copies. [Lab 04](day03/LAB04_NOTES.md)
5. **Lab 05 · Receive GPS events.** We used a local single Kafka broker and Spark Structured Streaming, restarted from the same checkpoint and reconciled receipts to distinct event IDs. [Lab 05](day04/LAB05_NOTES.md)
6. **Lab 06 · Approve trips.** We validated trusted and mixed inputs, retained the failed candidate, recorded the reasons for quarantine and rechecked the eligible rows. [Lab 06](day04/LAB06_NOTES.md)
7. **Lab 07 · Build and recover a release.** We pinned the approved trip and event snapshots, built eight products and rebuilt after a deliberate failure during a candidate release. [Lab 07](day05/LAB07_NOTES.md)
8. **Lab 08 · Serve the products.** We read the recovered release, reconciled BI totals, checked feature availability and reopened eight CSV exports to verify row counts and hashes. [Lab 08](day05/LAB08_NOTES.md)

## Key results by stage

### Bronze

| Source | Result after ingestion |
|---|---|
| Trips | Base and replay deliveries of 72 rows each. Bronze retained all 144 receipts, their payloads and source hashes. |
| Drivers and GPS | 6 driver rows and 216 GPS events in the original inputs. |

[Bronze report](results/day01/day01_bronze_crm1qttr/reports/bronze.json) · [Source inspection](results/day01/day01_bronze_crm1qttr/reports/source_inspection.json)

### Silver and dbt

| PySpark scenario | Bronze trip receipts | Silver trips | Fare total (SAR) |
|---|---:|---:|---:|
| Base plus replay / transform rerun | 144 | 72 | 1794.60 |
| Three late trips / retry of the same batch | 147 | 75 | 1875.60 |
| Late rows delivered under a new batch ID | 150 | 75 | 1875.60 |

The late fares were SAR 25.00, 27.00 and 29.00. dbt selected by `trip_id` and source revision, with an incremental lookback on ingestion time. Its four phases returned 72, 72, 75 and 75 trips. Business content matched within each replay pair even when the dbt table version advanced. [PySpark stages](results/day02/day01_bronze_crm1qttr/reports/day02_silver.json) · [dbt phase results](results/day02/dbt_validation_578ad9h6/reports/dbt_attempt.json) · [Fare reconciliation](day02/LAB03_NOTES.md)

### Delta correction

| State of trip SYN_T0001 | Delta version | Fare (SAR) | All 75 fares (SAR) |
|---|---:|---:|---:|
| Original revision | 1 | 18.00 | 1875.60 |
| Approved revision 2 | 2 | 23.00 | 1880.60 |
| Replay of revision 2 | 3 | 23.00 | 1880.60 |
| Stale revision redelivered | 4 | 23.00 | 1880.60 |

The first MERGE updated one trip. Both subsequent MERGEs updated zero. A conflicting SAR 24.00 payload at the same revision was rejected before MERGE. [Transaction report](results/day03/day01_bronze_crm1qttr/reports/day03_transactions.json) · [Trip-level record](day03/LAB04_NOTES.md)

### Streaming

| Phase | Kafka receipts | Distinct event IDs | End offsets, partitions 0 / 1 |
|---|---:|---:|---|
| Base | 216 | 216 | 108 / 108 |
| Checkpoint restart | 216 | 216 | 108 / 108 |
| Replay | 218 | 216 | 110 / 108 |
| Late event | 219 | 217 | 111 / 108 |

The restart kept the query identity and checkpoint. Two replayed messages advanced the offsets without adding business events. The late message carried a new event ID. Producer and consumer offsets reconciled. [Streaming report](results/day04/day01_bronze_crm1qttr/reports/day04_stream_latest.json)

### Quality gate

| Great Expectations input | Rows | Result and disposition |
|---|---:|---|
| Corrected Silver | 75 | Passed the trusted baseline check. |
| Mixed trip candidate | 82 | Failed as expected. We withheld the whole candidate and quarantined 7 rows. |
| New candidate | 75 | Passed revalidation and matched corrected Silver's business digest and SAR 1880.60 total. Approved for Day 5. |

[Quality report](results/day04/day01_bronze_crm1qttr/reports/day04_quality_latest.json) · [Row decisions](results/day04/day01_bronze_crm1qttr/reports/day04_quality/6c367a58559f4827ae947146de890d42/mixed_policy.json)

### Gold release

| Product | Grouping | Rows |
|---|---|---:|
| Hourly demand | City proxy and observed trip-start hour (UTC) | 75 |
| Daily driver activity | Driver and local trip-start date | 18 |

A candidate stopped after writing the first Gold table. Consumers could still read the previous complete release. The rebuild received release ID `048d456405aa4c15a57f10f222b49c0c` and reproduced all eight logical content hashes. [Release pointer](results/day05/day01_bronze_crm1qttr/reports/day05_gold_latest.json) · [Recovery report](results/day05/day01_bronze_crm1qttr/reports/day05_recovery.json) · [Product counts](results/day05/day05_metrics.json)

### BI reconciliation

| City proxy | Trips | Fare (SAR) |
|---|---:|---:|
| Dammam | 25 | 670.40 |
| Jeddah | 25 | 625.20 |
| Riyadh | 25 | 585.00 |
| **Total** | **75** | **1880.60** |

We counted GPS events per trip before joining them to the fact table. The 75 fact rows therefore carry each fare once and reconcile to 217 events. [Serving report](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json) · [Trip fact export](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/bi_fact_trips.csv)

![Trip fares by city: Dammam SAR 670.40, Jeddah SAR 625.20 and Riyadh SAR 585.00, 25 trips each, totaling SAR 1880.60](figures/fares_by_city.png)

### Decision-time features

| City proxy | Eligible completed trips in prior 24 h | Mean duration (s) | Future label |
|---|---:|---:|---|
| Dammam | 8 | 1470.00 | UNOBSERVED |
| Jeddah | 8 | 1350.00 | UNOBSERVED |
| Riyadh | 8 | 1230.00 | UNOBSERVED |

The decision cutoff was 03:05 UTC on 4 June 2026 for the prediction hour beginning at 04:00 UTC. The latest contributing source was available at 03:00 UTC in all three rows. We kept the future trip count out of the features. An empty target represents an unobserved outcome. A zero would assert that we observed the hour and counted no trips. [Feature export](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/ai_zone_hourly_features.csv) · [Label export](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/ai_zone_hourly_labels.csv) · [Serving checks](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json)

## Quality checks and tests

**dbt.** In each of the base, rerun, late and late-replay phases, 3 staging models succeeded, 13 gate tests passed and all 3 sources passed freshness. Each build completed 6 models and passed 23 tests (12 non-null, 4 unique and 7 SQL assertions), with zero warnings. Freshness used ingestion time with a 24-hour warning and a 48-hour error threshold. [dbt run report](results/day02/dbt_validation_578ad9h6/reports/dbt_attempt.json) · [Native build results](results/day02/dbt_validation_578ad9h6/dbt/commands/base_build/target/run_results.json)

**Delta.** On a constrained copy, a single append contained a valid probe and a fare of SAR −5.00. Delta rejected the entire append under `fare_nonnegative`. The copy retained its 75 rows, version 2 and original digest. On another copy, Delta rejected the unexpected `surcharge_sar` column before explicit schema evolution. A separate DELETE/RESTORE test returned a 74-row copy to its original 75 rows. [Constraint probe](results/day03/day01_bronze_crm1qttr/reports/day03_transactions.json) · [Maintenance report](results/day03/day01_bronze_crm1qttr/reports/day03_maintenance_latest.json)

**Great Expectations.** The three checkpoint results were [trusted pass](results/day04/day01_bronze_crm1qttr/reports/day04_quality/6c367a58559f4827ae947146de890d42/gx_trusted/checkpoint_result.json), [mixed fail](results/day04/day01_bronze_crm1qttr/reports/day04_quality/6c367a58559f4827ae947146de890d42/gx_mixed/checkpoint_result.json) and [rechecked pass](results/day04/day01_bronze_crm1qttr/reports/day04_quality/6c367a58559f4827ae947146de890d42/gx_rechecked/checkpoint_result.json). The failed run remains part of the evidence. We counted rejected rows once each, giving 7 of 82, or 8.54%. [Policy results](results/day04/day01_bronze_crm1qttr/reports/day04_quality/6c367a58559f4827ae947146de890d42/mixed_policy.json)

| Rejected trip ID | Reason recorded | Defect |
|---|---|---|
| Empty | `MISSING_TRIP_ID` | No key to identify or revise the trip |
| SYN_BAD002 | `INVALID_FARE` | Fare outside the allowed range |
| SYN_BAD003 | `UNKNOWN_DRIVER` | Driver SYN_D999 absent from the driver data |
| SYN_BAD004 | `INVALID_TIMESTAMP` | Invalid timestamp |
| SYN_BAD005 | `INVALID_DURATION` | Invalid duration |
| SYN_BAD006 | `INVALID_DISTANCE` | Distance of 0.00 km |
| SYN_BAD007 | `INVALID_CITY` | Missing city |

At the fixed scenario clock, delivery age was 240 s against a 300 s limit, and source-event age was 33540 s against a 43200 s limit. Approved and baseline city counts were 25 each across the three cities, giving total variation distance 0.0 against a 0.10 threshold. [Freshness and distribution report](results/day04/day01_bronze_crm1qttr/reports/day04_quality_latest.json)

**Day 5 recovery · 4 of 4 passed.** We observed the injected failure, retained the previous complete release, rebuilt under a new release ID and matched its content to the first release. [Failure record](results/day05/day01_bronze_crm1qttr/reports/day05_failures/961b74c1caf34e93b8425025fa51887f.json) · [Four recovery checks](results/day05/day01_bronze_crm1qttr/reports/day05_recovery.json)

**Day 5 serving · 16 of 16 passed.** The report records these checks for the recovered release. [Serving check results](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json)

| Checks | Count | What passed |
|---|---:|---|
| Product contracts | 8 | Schema and keys for each of the eight products listed below |
| BI totals and joins | 5 | Trip fact has 75 rows, foreign keys resolve, events are aggregated before joining, Gold and fact totals match, and grouped totals reconcile |
| Features and labels | 3 | Feature inputs were available by the cutoff, feature and label keys align, and unknown targets remain unfilled |

## Data products

| Product and CSV | One row represents | Exported rows |
|---|---|---:|
| [`gold.zone_hourly_demand`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/gold_zone_hourly_demand.csv) | City proxy and observed UTC trip-start hour | 75 |
| [`gold.driver_daily`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/gold_driver_daily.csv) | Driver and local trip-start date | 18 |
| [`bi.dim_zone`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/bi_dim_zone.csv) | City used as a zone proxy | 3 |
| [`bi.dim_driver`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/bi_dim_driver.csv) | Driver | 6 |
| [`bi.dim_date`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/bi_dim_date.csv) | Observed local trip date | 3 |
| [`bi.fact_trips`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/bi_fact_trips.csv) | Trip ID | 75 |
| [`ai.zone_hourly_features`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/ai_zone_hourly_features.csv) | City proxy, decision cutoff and prediction hour | 3 |
| [`ai.zone_hourly_labels`](results/day05/day01_bronze_crm1qttr/reports/serving/bd622bdd4a5642afbd5750e6180cb4c6/ai_zone_hourly_labels.csv) | City proxy and prediction hour | 3 |

## Repository structure

```text
masar-ai-data-engineering-ksu/
├── day01/                   STUDENT.ipynb and lab walkthroughs
├── day02/                   STUDENT.ipynb, lab walkthrough and dbt/ project
├── day03/ … day05/          Each contains STUDENT.ipynb and lab walkthroughs
├── data/masar-small-v1/      Fixed synthetic inputs
├── src/masar/                Pipeline implementation
├── config/day04_policy.json  Trip approval policy
├── docs/                     Setup, saving and verification guides
├── assessment/RUBRIC.md      Course marking criteria
└── student/
    ├── PROJECT_README.md
    ├── RUBRIC_EVIDENCE_MAP.md
    ├── BENCHMARKS.md
    ├── DECISIONS.md
    ├── GOVERNANCE.md
    ├── figures/              Charts used in this README
    ├── day01/ … day05/       LAB01–LAB08 notes and one REFLECTION.md per day
    └── results/day01/ … day05/   Daily reports and final CSV exports
```

[Rubric evidence map](RUBRIC_EVIDENCE_MAP.md)

## Quick start

1. Open the Day 1 notebook using its Colab badge above. Use a CPU runtime with Python 3.12 and Java 17. The recorded runtime was 2026.07 (Python 3.12.13, Java 17.0.19). Run setup and inspect its version report. The recorded course code was `e5d3d6977e9ae159b2df23e6d41625fd1029131f` and the fixture was `MASAR_SMALL_V1`. [Setup](../docs/SETUP.md)
2. Run Day 1 from the top. For Days 2–5, open that day's notebook in Colab, run setup and the restore cell, and use the previous day's `dayNN_handoff.zip` from `MyDrive/Masar_Project` if local state is unavailable. The restore checks the earlier reports and uses a separate local workspace. The Files panel also accepts the unchanged archive under `/content`. Keep live Delta writes on the runtime disk. [Restore instructions](../docs/SETUP.md)
3. Follow the cells in order: Day 1 Labs 01–02, Day 2 Lab 03, Day 3 Lab 04, Day 4 Labs 05–06, then Day 5 Labs 07–08. Day 4 starts Kafka locally. If that runtime has been deleted, start a fresh experiment from the Day 3 handoff. The handoff excludes broker storage, so an old checkpoint cannot resume against a new empty topic. [Day 4 restart boundary](day04/LAB05_NOTES.md)
4. Complete the notes and reflection, then run the daily save cell. Save the executed notebook with outputs using **File → Save a copy in GitHub**, selecting the fork, branch `main` and the same `dayNN/STUDENT.ipynb` path. Extract `outputs/dayNN_github.zip` and upload its small files with their relative paths intact. Retain the full `outputs/dayNN_handoff.zip` in **Masar_Project** for the Delta tables, logs and recovery state. [Saving guide](../docs/GIT_WORKFLOW.md)

## Governance

| Area | What we executed or recorded | Decision or boundary |
|---|---|---|
| Ownership | Mohammed documented the owner, operator, steward and consumer roles, with Khaled as teammate. | The owner approves purpose and access. The operator investigates failures, the steward explains rules, and the consumer selects an approved snapshot. These were classroom roles. |
| Lineage | Batch IDs and source hashes identify trip deliveries. Kafka topic, partitions, offsets and checkpoint identify GPS receipts. Gold pinned the approved trips and distinct events at Delta version 0 for both inputs. | The release manifest identifies the product versions, and each CSV has a row count and SHA-256 digest. |
| Access | We used synthetic inputs, a loopback-only broker, separate run paths, validation and quarantine. | Raw identifiers are intended for operator and steward use. Authentication, TLS, multi-user permissions and row-level access remained design proposals. |
| Retention | We retained failed-candidate evidence and daily recovery archives. We ran Delta VACUUM only as a 168-hour dry run, with zero files deleted. | Learning evidence is retained through submission and review. Kafka's 168-hour log setting and Delta's file retention serve different purposes. Neither establishes an organizational retention period. |

[Governance record](GOVERNANCE.md) · [Day 5 input lineage](day05/LAB07_NOTES.md)

## Daily reflections

| Day | Question answered from the run |
|---|---|
| [Day 1](day01/REFLECTION.md) | Why do 144 receipts represent 72 trips, and why keep both deliveries? |
| [Day 2](day02/REFLECTION.md) | Why does the late-file replay leave Silver at 75 trips? |
| [Day 3](day03/REFLECTION.md) | Why does replaying the correction leave the fare at SAR 23.00? |
| [Day 4](day04/REFLECTION.md) | What must pass before the remaining 75 rows can be approved? |
| [Day 5](day05/REFLECTION.md) | How can 75 trip facts and three city-level feature rows both be complete? |

## Interpretation and limitations

We traced a SAR 5.00 correction from one synthetic trip to the final BI total, retained both replayed GPS messages, and recovered a complete release after an interrupted build. These results establish reconciliation and repeatability for the supplied fixture in one Colab runtime at a time.

The data are small and synthetic. The local single broker and single-writer runs give no evidence of production throughput, broker failover or concurrent-writer behavior. We injected a failure after one table write in one Spark session. We did not simulate a machine crash or demonstrate a multi-table ACID transaction. The feature and label exports demonstrate cutoff handling. The future outcomes are unobserved, and we did not train a model or measure prediction accuracy. [Recovery scope](results/day05/day01_bronze_crm1qttr/reports/day05_recovery.json) · [Serving scope](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json)

## Final version

Repository: [moh-hash1/masar-ai-data-engineering-ksu](https://github.com/moh-hash1/masar-ai-data-engineering-ksu)  
Branch: `main`  
The final commit SHA is given in the private submission message.
