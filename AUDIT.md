# Audit: SkyBridge airport-hour delay alerts

## Executive finding

The October 100% score is an artifact of the evaluation construction. It does not show that the model predicted unseen airport-hours. The starter notebook makes a `local` and a `network` desk copy of every labeled record, trains 1-nearest-neighbor on the local copies, and evaluates on network copies. Those paired records have identical features and labels, so every evaluation record has its own labeled twin in the training set.

The replacement uses one row per normalized airport-hour, selects only message snapshots available before the hour begins, and evaluates chronologically under a top-30% dispatch capacity policy.

## Evidence and findings

- The source roster has 17,803 rows: 14,801 with archive outcomes and 3,002 without outcomes. The normalized airport-hour key is unique; airports are JFK, LGA and EWR (including padded lowercase legacy spellings).
- Reconstructing the starter desk expansion gives 14,801 local fit rows and 14,801 network QA rows. All 14,801 QA cases have an identical labeled case in training. This directly explains its 100% identity-match accuracy.
- The starter selects the last message by issue time without a decision-time cutoff. A snapshot issued or received after the target hour begins is future information. It also uses `pressure`, which the fieldbook says is revised during archive settlement but excluded from live exports.
- The starter includes `flights_scheduled_next_hour` and `flights_scheduled_today`, which describe periods beyond the current target hour. It also scales all rows before evaluation, allowing validation distribution into preprocessing.
- Archive labels cover January–October. November–December have no outcomes in the supplied file, so final predictions can be produced but cannot be scored here.

## Fixes and what changed

1. **Removed the desk duplication.** Training and evaluation each use one airport-hour row. The row key is normalized airport plus local timestamp; no duplicates were present in the supplied roster.
2. **Enforced point-in-time message availability.** For each case, eligible snapshots must have both `issued < hour_start` and `received < hour_start`. The selected snapshot is the greatest issue time, breaking ties by greatest receipt time. A selected snapshot is used whole; later versions never fill earlier nulls. Message absence and unavailable measurements have explicit missing indicators.
3. **Removed unavailable or future predictors.** Excluded settlement-adjusted `pressure`, next-hour and daily schedule totals, partition, and identifiers. Kept the previous-evening schedule values, current-hour scheduled counts, local calendar seasonality, and pre-hour operational message fields. Values below −120 are treated as unavailable per the fieldbook.
4. **Used chronological validation.** July–August is predicted by a model fit on January–June. September–October is predicted by a model fit on January–August. Scaling statistics are learned from each training period only. For final predictions, the model is refit on January–October and applied to November–December.
5. **Applied the dispatch capacity rule.** Within each validation period, alerts go to the highest-scoring airport-hours, capped at `floor(0.30 × period size)` alerts, with case ID as the deterministic tie-break. The same policy is applied to November–December.

## Validation results

| Validation period | Train months | Rows | Alerts | Share | TP | FP | FN | Precision | Recall | F2 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| July–August | Jan–Jun | 3,113 | 933 | 30.0% | 752 | 181 | 365 | 0.806 | 0.673 | **0.696** |
| September–October | Jan–Aug | 3,028 | 908 | 30.0% | 308 | 600 | 84 | 0.339 | 0.786 | **0.622** |

F2 is `5 × precision × recall / (4 × precision + recall)`. The second period shows why accuracy alone is not a dispatch objective: within the fixed capacity, recall is prioritized and precision is lower. These are two temporal validation windows, not a claim of performance on every season or future operating regime.

## How to review and reproduce

Run all cells in `notebook.ipynb` from this directory with Python 3.10 or newer. It uses only the Python standard library and the three CSV files. The notebook contains the audit reconstruction, point-in-time feature assembly, training, validation metrics, and final prediction export. Outputs are saved under `outputs/`.

The final `predictions.csv` contains 3,002 November–December airport-hour rows, with 900 alerts (30.0%). Their outcomes are unavailable by design, so do not interpret this as measured final-period performance.

## Remaining failure modes

- A schedule or message can be technically available before the cutoff but still be wrong, stale, or delayed in a way not represented by the archive.
- The supplied data have only one year. Seasonal validation is limited to two windows within that year; disruptions, weather, staffing, runway changes, and future traffic patterns can shift.
- Outcome quality and the 15-minute label definition come from the supplied archive; errors in those labels would affect training and validation.
- Capacity is enforced across each whole validation/prediction period. A live dispatch system may need rolling hourly capacity, station-specific limits, alert persistence rules, and operational overrides.
- A standard logistic model may miss nonlinear interactions. Model choice and capacity policy should be reassessed using later labeled data and actual crew constraints.
