# 🌍 Global Seismic Activity Analysis — KDD Final Project

**Course:** Data Analysis (MACSIN4A2225) — Hugo ALATRISTA-SALAS
**Dataset:** USGS Earthquakes, magnitude ≥ 4.5, worldwide, 19 Apr → 19 May 2026 (472 events)

A complete **Knowledge Discovery in Databases (KDD)** pipeline on a real multidimensional dataset:
temporal (`time`), spatial (`latitude`/`longitude`/`depth`), and analytical (`mag`, `magType`, …) dimensions.

## Team & missions
| # | Member | Mission |
|---|--------|---------|
| 1 | **Hajar [NOM]** (lead) | Data loading, exploration, GitHub/README, dashboard assembly |
| 2 | Membre 2 | Grouping query |
| 3 | Membre 3 | Frequent pattern mining (Apriori) |
| 4 | Membre 4 | Temporal forecasting (Holt) |
| 5 | Membre 5 | Spatial clustering (DBSCAN) |

## What the project does
1. **Exploration** — shape, dtypes, missing values, value ranges + dataset description.
2. **Grouping query** — earthquakes per region, strongest event, mean depth.
3. **Frequent pattern mining** — Apriori association rules on discretised attributes.
4. **Temporal forecasting** — Holt exponential smoothing of daily quake counts (7-day horizon).
5. **Spatial clustering** — DBSCAN (haversine) revealing tectonic zones / the Ring of Fire.
6. **Dashboard** — five visualisations combined in a self-contained `dashboard.html`.

Each chart is displayed inline right after its query, then interpreted in a markdown cell.

## Repository structure
```
.
├── HajarNOM_notebook.ipynb     # main notebook (all functions + main block)
├── data/
│   └── earthquake.csv          # USGS source dataset
├── outputs/
│   └── dashboard.html          # dashboard evidence
├── HajarNOM_slides.pdf         # presentation
└── README.md
```

## How to run
```bash
pip install pandas numpy matplotlib plotly scikit-learn statsmodels mlxtend jupyter
jupyter notebook HajarNOM_notebook.ipynb   # Run All
# the dashboard is written to outputs/dashboard.html
```

## Tech stack
pandas · numpy · matplotlib · plotly · mlxtend (Apriori) · scikit-learn (DBSCAN) · statsmodels (Holt)

## Use of LLM
An LLM assisted us as described in the notebook (approach suggestions, function structure, debugging); the prompts are disclosed there. All code was reviewed, executed and validated by the team.
