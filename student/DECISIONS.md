# Architecture decision log


## Decision
Use a lakehouse with Bronze, Silver and Gold layers on Delta, computed by Spark on a schedule. Alternative considered: overwriting plain CSV files and reporting directly from them.

## Reason and evidence
Bronze kept both trip deliveries (144 receipts, 72 trips) with batch and source file metadata, and version 0 stayed readable. Cost assumption: scheduled 185 TU against always-on 1460 TU.

## Consequences
- More moving parts than plain files, and Delta read slower than CSV on this small sample (median 1.386 s against 0.204 s).
- Raw history grows, so deduplication is needed in Silver and retention must be decided.
- Data is synthetic.
- Reconsider scheduling near 23.25 work hours per day or if lower latency is required.
