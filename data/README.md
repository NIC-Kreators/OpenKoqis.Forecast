# Data

This directory holds sensor datasets used by `OpenKoqis.Forecast`. Raw downloads are never edited in place.

## Mildura RRC Smart Bin Fill Levels

- **Source:** https://data.gov.au/data/dataset/mildura-rrc-smart-bin-fill-levels
- **Licence:** [CC BY 3.0 AU](https://creativecommons.org/licenses/by/3.0/au/) — credit Mildura Rural City Council.
- **Notice of changes:** The raw CSV in `data/raw/` is unmodified. For modeling and the replay JSON export, sensor error codes (`99`/`9999`) were removed, distances were converted to estimated fill percentages (`p99` depth from training dates), causal lag/rolling features were added, incomplete 24 h windows were dropped, and leak-free evaluation splits were generated.
- **File:** `data/raw/mildura-bin-sensor-data.csv` (42,061 data rows, 7 bins, December 2021 to September 2023).
- **Staged on:** 2026-12-28 (unmodified raw CSV; excluded from Git via `.gitignore`).

### Known caveats

- `Calibrated Value` is **distance to the waste in mm**, not fill percentage (smaller distance means a fuller bin). `Raw Value` equals `Calibrated Value` everywhere, with `Calibration = 1` and `Offset = 0`.
- Values `99` (214 rows) and `9999` (292 rows) are sensor error codes (506 rows total). Remove them **before** estimating bin depth.
- Physical bin depths are not published. Depth is estimated per bin as the 99th percentile of `distance_mm` over the training period (`gathered_at < TRAIN_END`); for an unseen bin in leave-one-site-out evaluation, that bin's own pre-cutoff readings act as a calibration substitute.
- There is no cleaning log. A sharp drop in fill level (`< -20` percentage points between consecutive readings) is only a *probable* cleaning event.
- Timestamps are UTC. Local hour and weekday are computed in `Australia/Melbourne` time.
- Temperature and bin volume are absent; do not invent them.
- There are 7 bins across only 5 physical sites: `mil-bin01` + `mil-bin02` stand next to each other, and `mil-bin03` + `mil-bin04` stand next to each other.
- Sampling cadence is ~1 hour for bins `01`–`04` (ending 2023-04-02) and ~4 hours for bins `06`–`08` (ending 2023-09-14).
