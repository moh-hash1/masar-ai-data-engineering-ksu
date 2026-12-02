# Masar Mini-Lakehouse

Modern Data Engineering for AI Systems (SDA-DSC-214), King Saud University cohort. Course materials by Meaad Al-Marri and [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy. [KSU course](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem and architecture

Repeated deliveries can inflate trip totals. Late trips and corrected fares can also put finance and operations reports out of sync. The pipeline keeps delivery receipts in Bronze, resolves trip identity and revisions in Silver, then releases reconciled BI facts and historical AI features in Gold. An overwrite-only CSV workflow would lose delivery history. A warehouse supports structured reporting, while raw file storage preserves incoming feeds. Delta provides versioned tables and schema checks on retained files. Spark compute runs in Colab. Drive stores recovery archives independently of the temporary runtime. Scheduled compute was 185 TU versus 1460 TU always-on under the [recorded assumptions](BENCHMARKS.md).

**Run order:** raw trips, drivers and GPS → Bronze → typed staging and Silver/dbt → Delta correction → Kafka stream and GX approval → Gold release → BI/AI CSV exports.

## Reproduce

[Day 1](../day01/STUDENT.ipynb) · [Day 2](../day02/STUDENT.ipynb) · [Day 3](../day03/STUDENT.ipynb) · [Day 4](../day04/STUDENT.ipynb) · [Day 5](../day05/STUDENT.ipynb)

Use the pinned course code e5d3d6977e9ae159b2df23e6d41625fd1029131f and MASAR_SMALL_V1. Select the documented CPU runtime (2026.07, Python 3.12 and Java 17). Run setup, restore the preceding handoff locally and execute the daily cells in order. Save the executed notebook separately. The daily handoff contains Delta files, logs, reports and prior dbt evidence. See [setup](../docs/SETUP.md) and [decisions](DECISIONS.md).

| Stage | Observed | Evidence |
|---|---|---|
| Bronze and scans | 144 trip receipts, 72 trip IDs. CSV and Delta v0 reconciled on 72 trips. | [Lab 01](day01/LAB01_NOTES.md), [Lab 02](day01/LAB02_NOTES.md) |
| Silver and dbt | 72 base trips; 75 after late arrivals, SAR 1875.60. Replay preserved business content. | [Lab 03](day02/LAB03_NOTES.md) |
| Delta | The approved fare changed from 18 to 23 once. Total SAR 1880.60. | [Lab 04](day03/LAB04_NOTES.md) |
| Kafka and GX | 219 receipts, 217 distinct events. The 82-row candidate failed; 7 quarantined and 75 separately revalidated. | [Lab 05](day04/LAB05_NOTES.md), [Lab 06](day04/LAB06_NOTES.md) |
| Gold, BI and AI | 75 trips, SAR 1880.60, 217 events; 8 products and CSV exports. | [Recovery](results/day05/day01_bronze_crm1qttr/reports/day05_recovery.json), [Serving](results/day05/day01_bronze_crm1qttr/reports/day05_serving_latest.json) |

## Evidence and limits

Daily reflections: [Day 1](day01/REFLECTION.md) · [Day 2](day02/REFLECTION.md) · [Day 3](day03/REFLECTION.md) · [Day 4](day04/REFLECTION.md) · [Day 5](day05/REFLECTION.md). [Lab 07](day05/LAB07_NOTES.md) records the failed and recovered releases. [Lab 08](day05/LAB08_NOTES.md) reports BI and feature values. Selected release: 048d456405aa4c15a57f10f222b49c0c. [Governance](GOVERNANCE.md) records the roles, approved inputs, access assumptions and retention decision. The fixture is synthetic. This single-runtime exercise does not demonstrate production scale, enforced multi-user access or an observed future label. Historical contributor credits remain in the daily notes.

## Submission version

[Project repository](https://github.com/moh-hash1/masar-ai-data-engineering-ksu), branch main. The final SHA must be taken from the published version after review and included in the private submission.
