# Renewable Energy Demand & Policy Analysis (OWID)

OWID energy-panel EDA and baseline renewables-share trend analysis for selected countries (1990-2022).

## Problem
Explore renewable energy adoption trends and test a simple baseline forecast using available OWID energy panel data (scoped to defensible claims).

## Approach
Scoped conflicting original proposals to the available data, ran EDA for selected countries (World/US/UK/India/China/Germany, 1990-2022), and built a baseline linear trend model for renewables share with explicit limitations.

## Results (from executed run)
| Model | Target | Train | Test | MAE | RMSE | R2 |
| --- | --- | --- | --- | --- | --- | --- |
| Linear Regression (year->renewables share, World) | renewables_share_energy | <=2015 | >2015 | 2.7316 | 2.8886 | -5.5185 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/energy_renewables_analysis.ipynb` — source notebook
  - `notebooks/energy_renewables_analysis.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute energy_renewables_analysis.ipynb --output energy_renewables_analysis.executed.ipynb
```

## Data
OWID/Global Data on Sustainable Energy (`archive (1)/World Energy Consumption.csv`). Local copy used for execution; source noted in portfolio docs.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
