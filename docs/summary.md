# OpenKoqis.Forecast — Mildura Experiment Summary

**Status:** Experimental — initial baseline study on public data, not a final production model.
**Dataset:** Mildura RRC Smart Bin Fill Levels
**Source code:** [`notebooks/fill_level_forecast.ipynb`](../notebooks/fill_level_forecast.ipynb)

## 1. Problem

OpenKoqis monitors smart waste bins so dispatchers only send trucks to bins that need a visit. We predict **the highest `fill_level` (%) a bin will reach in the next 24 hours** (`target_peak_24h`), using `>= 60%` as the visit threshold.

Another natural target formulation is time-to-full ("hours until 90% or 100% full"). On the Mildura dataset, however, bins are emptied before they overflow: across all `41,555` clean readings (`708` fill cycles), the highest recorded fill is **`84.34%`** — zero cycles reach `90%` or `100%`, so a time-to-full label rarely exists here. By contrast, `target_peak_24h` is valid on **`40,925 / 41,555` (`98.5%`)** readings and maps directly to a daily dispatch threshold. Time-to-full can be revisited once OpenKoqis collects data from bins that regularly approach capacity. Mandatory hygiene rules (for example, emptying every bin after 24–72 h regardless of fill) stay in deterministic backend logic alongside the forecast.

## 2. Data

- **Dataset:** Mildura RRC Smart Bin Fill Levels — ultrasonic distance sensors ([data.gov.au](https://data.gov.au/data/dataset/mildura-rrc-smart-bin-fill-levels), **[CC BY 3.0 AU](https://creativecommons.org/licenses/by/3.0/au/)**, credit Mildura Rural City Council). *Changes:* raw error codes removed, distances converted to fill %, causal lag/rolling features added, incomplete 24 h windows dropped, and leak-free splits + replay JSON generated.
- **Coverage:** December 2021 to September 2023; 7 bins across **5 physical sites** (`mil-bin01`+`mil-bin02` stand **`4.2 m`** apart; `mil-bin03`+`mil-bin04` stand **`11.2 m`** apart; `mil-bin06`, `07`, `08` are separate sites).
- **Cleaning (`42,061` → `40,925` rows):** `0` nulls, `0` exact duplicate `(bin_id, gathered_at)` rows; dropped **`506`** sensor error codes (`99`: `214`, `9999`: `292`) *before* estimating depths (leaving them in makes `p99` depth `9,999 mm` for `mil-bin03` and `mil-bin08`); dropped **`630`** incomplete 24 h target windows (`106` tail, `524` with `< 4` readings in the next 24 h).
- **Positive rate (`target_peak_24h >= 60%`):** `15.0%` overall (`18.9%` in Time split test).

## 3. Method

- **Depth & target:** Convert inverted distance (mm) to `fill_level` (0–100%) using each bin's 99th-percentile distance strictly before `TRAIN_END` (`2023-02-04T22:33:58Z`), clipped to `[0, 100]`.
- **10 causal features:** `fill_level`, `fill_lag_6h`/`24h`/`168h` (missing rates `0.88%`/`2.59%`/`5.31%`, filled with current `fill_level`), 24 h trailing mean/min/max, `hours_since_cleaned` (probable drops `< -20 pp` or gaps `> 48 h`), and `Australia/Melbourne` hour and weekday. Automated checks pass: zero NaNs, max lag offsets `{6: -3.0, 24: -21.0, 168: -165.0}` h, Time split gap **`24.45 h`**, zero bin/site overlap across LOSO folds.
- **Models (`RANDOM_STATE = 42`):** Two baselines (`Training Mean`, `Persistence`: peak = current fill) and three scikit-learn models (`Linear Regression` with fold-fit `StandardScaler`, `Random Forest` 200 trees, `Gradient Boosting` via `HistGradientBoostingRegressor`).
- **Three evaluation setups:** Time split (`32,756` train, `111` dropped gap, `8,058` test), Leave-One-Site-Out (5 whole-site folds), and **invalid** shuffled 5-fold Random split (leakage demonstration only).

## 4. Results

| Setup | Model | MAE (pp) | RMSE (pp) | R² | Precision | Recall | F1 (`>=60%`) |
|---|---|---:|---:|---:|---:|---:|---:|
| Time split | Training Mean | 16.78 | 20.69 | -0.179 | 0.000 | 0.000 | 0.000 |
| Time split | Persistence | 9.84 | 15.36 | 0.350 | 0.902 | 0.461 | 0.610 |
| Time split | Linear Regression | 7.95 | 11.68 | 0.624 | 0.803 | 0.648 | 0.717 |
| Time split | Random Forest | 7.99 | 11.17 | 0.656 | 0.823 | 0.628 | 0.712 |
| Time split | Gradient Boosting | **7.85** | **10.99** | **0.667** | 0.800 | 0.641 | 0.712 |
| Leave one site out | Training Mean | 18.32 | 21.52 | -0.033 | 0.000 | 0.000 | 0.000 |
| Leave one site out | Persistence | **8.05** | 13.35 | 0.603 | 0.940 | 0.528 | 0.676 |
| Leave one site out | Linear Regression | 9.04 | 13.18 | 0.612 | 0.866 | 0.555 | 0.676 |
| Leave one site out | Random Forest | 9.43 | **12.25** | **0.666** | 0.854 | 0.548 | 0.668 |
| Leave one site out | Gradient Boosting | 9.74 | 12.73 | 0.639 | 0.853 | 0.574 | **0.686** |
| Random split (leaky) | Training Mean | 17.83 | 21.18 | -0.000 | 0.000 | 0.000 | 0.000 |
| Random split (leaky) | Persistence | 8.05 | 13.35 | 0.603 | 0.940 | 0.528 | 0.676 |
| Random split (leaky) | Linear Regression | 6.96 | 10.31 | 0.763 | 0.879 | 0.679 | 0.766 |
| Random split (leaky) | Random Forest | 4.35 | 7.53 | 0.873 | 0.915 | 0.760 | 0.830 |
| Random split (leaky) | Gradient Boosting | 5.34 | 8.25 | 0.848 | 0.890 | 0.731 | 0.803 |

On Time split, all three ML models beat `Persistence` by `1.85–2.00 pp` MAE and are **nearly tied** (`7.85`–`7.99 pp`, `0.15 pp` spread). On **pooled Leave-One-Site-Out MAE**, all three lose to `Persistence` (`9.04–9.74` vs `8.05 pp`) because calm `site_03_04` (`19,597` rows, `47.9%` of data) gives `Persistence` **`4.94 pp`** vs **`9.59–9.98 pp`** for ML. On an **unweighted 5-site mean**, ML edges out `Persistence` (`8.66` LR, `8.95` RF, `9.10` HGB vs `9.14 pp`), and cuts errors on busier sites (`site_01_02`: `11.44` → `8.60 pp`; `site_08`: `16.55` → `11.81 pp`).

## 5. Prior Work & Contribution

Forecasting the 24-hour peak on Mildura is **not new** — we cite prior public work ([Yman-dev/Smart-City-Waste-Management-Big-Data-ML](https://github.com/Yman-dev/Smart-City-Waste-Management-Big-Data-ML)) and do not claim to be first. Our contribution answers two operational questions it does not report on:

1. **Unseen-site generalization:** Holding out *whole sites* (not single bins) reveals that a global model does not beat `Persistence` on pooled MAE when a calm site dominates — critical for OpenKoqis because newly installed bins have no history.
2. **Leakage quantification:** A shuffled random split barely changes `Linear Regression` (`-0.99 pp` vs Time split, `-2.08 pp` vs LOSO) and leaves `Persistence` untouched (`8.05 pp`), yet slashes `Random Forest` MAE by **`3.65 pp` (`45.6%`)** vs Time split and **`5.09 pp` (`53.9%`)** vs LOSO (`Gradient Boosting`: **`2.51 pp` / `32.0%`** and **`4.40 pp` / `45.2%`**).

## 6. Operational Policy for OpenKoqis

- **Cold-start switchover (post-day-91 eval, 24 h gap):** At `0` days of new-site history, `Persistence` (`8.49 pp` pooled MAE) beats all three ML models (`9.40–9.72 pp`). With `14–30` days, `Linear Regression` briefly worsens on `site_03_04` (`11.89–12.02 pp`). Pooled MAE crosses below `Persistence` at **day 60** for `Linear Regression` (`8.10 pp`, `8.07 pp` at day 90) and **day 90** for `Gradient Boosting` (`8.44 pp`), while `Random Forest` reaches `8.52 pp` at day 90. On calm `site_03_04` alone, 90 days (`7.61–7.70 pp`) has still not caught `Persistence` (`5.60 pp`). **Policy:** default newly installed bins to `Persistence` for the first **60–90 days** of `BinHistory`.
- **Threshold trade-off (`τ`, zero retraining) & hygiene cost:** Lowering `Gradient Boosting`'s alert cutoff from `60%` to `50%` cuts missed `>= 60%` peaks from **`35.9%` to `18.8%`** (Recall `0.641` → `0.812`), raising visit rate from `15.1%` to `27.1%` (Precision `0.565`, F1 `0.666`). Adding `age >= 72 h` on top of `HGB >= 60%` reaches almost the same Recall (`0.808`) but pushes visits to **`55.8%`** — more than double `HGB >= 50% only`.
- **Real replay export:** `data/processed/mildura_replay.json` (`466.7 KB`, `220` six-hour causal frames, `2023-02-06` to `2023-04-01` UTC, median `7/7` active bins; generated locally and gitignored) feeds `OpenKoqis.WebClient` Mock mode with real Time-split test predictions using OpenKoqis schema names.

## 7. Limitations

- **Small fleet:** Only 7 bins / 5 sites in one council; `site_03_04` is `47.9%` of rows.
- **Unpublished depths:** `p99` estimation on an unseen bin's pre-cutoff readings is a calibration step; real OpenKoqis bins will know physical depth at installation.
- **Heuristic cleanings & missing context:** No real `BinCleaning` log, temperature, weather, events, or bin volume.
- **Uneven sampling & end dates:** Bins `01–04` (1 h) end Apr 2023; bins `06–08` (4 h) run to Sep 2023, growing from **`12.6%`** of train to **`43.9%`** of Time-split test.
- **Missed peaks at 60%:** Recall is **`0.628–0.648`** (Time split) and **`0.548–0.574`** (LOSO), leaving ~35–45% of `>= 60%` events unflagged unless `τ` is lowered.
