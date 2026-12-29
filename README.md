# SkyBridge airport-hour delay alerts

This project audits the starter notebook’s reported perfect accuracy and rebuilds a time-safe alert pipeline for JFK, LaGuardia and Newark. The audit finds that the starter trained on local desk copies and scored their identical network desk copies, creating a guaranteed nearest-neighbor match. The corrected notebook uses only pre-hour information, chronological validation, and a 30% alert-capacity policy.

## Files

- `notebook.ipynb` — audit evidence, feature construction, model training, temporal validation, and November–December predictions. Saved cell outputs are included.
- `AUDIT.md` — findings, fixes, validation results, and limitations.
- `AI_USE.md` — AI assistance and verification record.
- `roster.csv`, `messages.csv`, `outcomes.csv` — supplied input data.
- `outputs/validation.csv` — out-of-fold July–October scores and decisions.
- `outputs/predictions.csv` — November–December scores and alert decisions; outcomes are unavailable.
- `outputs/policy.json` — cutoff and capacity policy.

## Requirements

Python 3.10 or newer. The notebook uses only the standard library; Jupyter Notebook or JupyterLab is needed to open it interactively.

## Reproduce

1. Keep the three input CSV files beside `notebook.ipynb`.
2. Open the notebook and run all cells from top to bottom.
3. The notebook writes the three files under `outputs/`.

Validation uses July–August trained on January–June and September–October trained on January–August. It reports F2 scores of 0.696 and 0.622, respectively, with at most 30% of rows alerted in each validation period. November–December predictions are fit on January–October and are not scored because labels are not supplied.
