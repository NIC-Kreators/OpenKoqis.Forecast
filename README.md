# OpenKoqis.Forecast

The experimental fill-level forecasting component of **OpenKoqis**, an open-source, self-hosted waste monitoring platform. It explores predicting **the highest fill level (%) a smart waste bin will reach in the next 24 hours**, so dispatchers know which bins need a visit.

> **Status: Experimental / Work in Progress**
>
> This repository is an early research workspace for testing datasets, features, evaluation setups, and baseline models — **not a final or production-ready model**. Current results are preliminary and experimentation will continue before implementing a production model. This repository may eventually be retired or migrated into a module inside [`OpenKoqis.Api`](https://github.com/NIC-Kreators/OpenKoqis.Api) running inference in a `.NET` runtime (for example, via ONNX) once a model proves worth deploying.

## OpenKoqis Ecosystem

| Repo | Purpose |
|---|---|
| [OpenKoqis](https://github.com/NIC-Kreators/OpenKoqis) | Shared instructions and links across the platform |
| [OpenKoqis.Api](https://github.com/NIC-Kreators/OpenKoqis.Api) | .NET backend (owns the domain model) |
| [OpenKoqis.WebClient](https://github.com/NIC-Kreators/OpenKoqis.WebClient) | Web interface |
| [OpenKoqis.Forecast](https://github.com/NIC-Kreators/OpenKoqis.Forecast) | This repo: experimental fill-level forecasting in Python |

## Current Findings (Mildura Experiment)

Two operational questions guide the initial study on real municipal sensor data:

> *Does a fill-level model work on a bin it has never seen, and how much does a careless evaluation exaggerate its quality?*

Headline results from [`notebooks/fill_level_forecast.ipynb`](notebooks/fill_level_forecast.ipynb) (MAE in percentage points):

- **Time split (24.45 h gap):** `Linear Regression` `7.95`, `Random Forest` `7.99`, and `Gradient Boosting` `7.85` all beat `Persistence` (`9.84`), and are nearly tied with each other (`0.15 pp` spread).
- **Unseen sites (Leave-One-Site-Out):** `Persistence` (`8.05`) beats all three models on pooled MAE (`9.04–9.74`), driven by calm `site_03_04` (`47.9%` of rows). On an unweighted 5-site mean, ML edges out `Persistence` (`8.66–9.10` vs `9.14`). Cold-start experiments suggest a newly installed bin needs roughly **60–90 days** of per-site history before ML consistently catches up to `Persistence`.
- **Random split leakage (invalid):** Shuffling neighbouring hourly readings exaggerates `Random Forest` MAE by **`53.9%`** vs Leave-One-Site-Out (`4.35` vs `9.43`, and `7.99` on Time split).

See [`docs/summary.md`](docs/summary.md) for the full metrics table, operational notes, and limitations.

## Key Files

- [`notebooks/fill_level_forecast.ipynb`](notebooks/fill_level_forecast.ipynb) — end-to-end analysis, leakage checks, metrics table, 6 charts, cold-start curve, threshold trade-off, and replay JSON export
- [`docs/summary.md`](docs/summary.md) — concise summary of the Mildura experiment (problem, data, method, results, and limitations)
- [`data/README.md`](data/README.md) — dataset documentation, attribution, and known caveats
- `data/processed/mildura_replay.json` — generated locally by the notebook (`220` six-hour causal test frames for `OpenKoqis.WebClient` Mock mode); excluded from Git via `.gitignore`

## Run

Raw sensor data is not committed to Git. Download the CSV described in [`data/README.md`](data/README.md) and place it at `data/raw/mildura-bin-sensor-data.csv`, then run:

```bash
uv sync
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/fill_level_forecast.ipynb
```

## Prior Work

Forecasting 24-hour peak fill on this dataset is not new. We cite [Yman-dev/Smart-City-Waste-Management-Big-Data-ML](https://github.com/Yman-dev/Smart-City-Waste-Management-Big-Data-ML) and do not claim to be first.

## Data Attribution

**Data Source:** *Mildura RRC Smart Bin Fill Levels* (ultrasonic sensor readings) by **Mildura Rural City Council**, originally published on [data.gov.au](https://data.gov.au/data/dataset/mildura-rrc-smart-bin-fill-levels), used under **[CC BY 3.0 AU](https://creativecommons.org/licenses/by/3.0/au/)**.

**Notice of Changes:** The raw CSV in `data/raw/mildura-bin-sensor-data.csv` is kept unmodified. For model training, evaluation, and replay export, sensor error codes (`99`/`9999`) were removed, distances (mm) were converted to estimated fill percentages, causal lag and rolling features were engineered, incomplete 24-hour target windows were dropped, and leak-free evaluation splits were generated. No third-party logos or government branding are included.
