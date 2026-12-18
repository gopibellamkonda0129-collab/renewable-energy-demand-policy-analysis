# Renewable Energy Demand and Policy Analysis

**Gopi Bellamkonda** · Academic data science portfolio project

OWID energy-panel EDA and a transparent baseline analysis of renewables-share trends for selected countries.

## Overview

This project scopes the available energy data to a defensible question, explores renewables and consumption trends from 1990-2022, and fits a simple linear trend model with explicit limitations.

## Approach

- Scoped conflicting original proposals to the available OWID panel data.
- Analyzed World, US, UK, India, China, and Germany from 1990-2022.
- Fit a baseline linear trend model for renewables share and reported test-set error honestly.

## Key results

| Model | Target | Train / test | MAE | RMSE | R² |
|---|---|---|---|---|---|
| Linear Regression (year → renewables share, World) | renewables_share_energy | ≤2015 / >2015 | 2.7316 | 2.8886 | -5.5185 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute energy_renewables_analysis.ipynb --output energy_renewables_analysis.executed.ipynb
```

## Data

OWID Global Data on Sustainable Energy. The raw CSV is retained locally and is not present in the current committed tree.

## Notes

The negative test R² shows that the simple linear trend does not generalize to the held-out years; the result is reported as a baseline, not a forecast claim. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
