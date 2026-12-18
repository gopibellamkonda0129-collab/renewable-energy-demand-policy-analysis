# Renewable Energy Demand and Policy Analysis (OWID Panel)

## Overview
Scoped exploratory analysis of OWID/energy-panel data (1990-2022) for selected countries (World, US, UK, India, China, Germany). The original folder contained conflicting proposals (smart-grid forecasting vs renewable adoption/policy); this portfolio uses a defensible scope aligned with the available data.

## Research question
How have primary energy consumption, renewables share, and electricity carbon intensity evolved, and can a simple baseline forecast world renewables share?

## Dataset
- `World Energy Consumption.csv` (22,012 rows, 129 columns). Local copy used during execution; raw data not committed to GitHub.
- Source noted: Our World in Data / Kaggle energy consumption dataset

## Results (executed run)
- Trend figures: `reports/figures/`.
- Naive linear baseline for World renewables share (train <=2015, test >2015): MAE 2.73, RMSE 2.89, R² -5.52 (underestimates post-2015 acceleration).
- 2022 snapshot: `reports/snapshot_2022_selected_countries.csv`.

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute energy_renewables_analysis.ipynb --output energy_renewables_analysis.executed.ipynb
```

## Limitations
- Not smart-grid meter data; no causal policy evaluation.
- Naive linear forecast is inadequate for nonlinear transition.
- OWID panel has missing values by country/year.

## Authorship / attribution
- Original proposal materials were present in the local project folder; portfolio code/documentation was prepared by Gopi Bellamkonda.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
