# camtrap-101

Basic data management and analysis for wildlife camera traps.

A hands-on training kit: you organise raw camera-trap photos, build a record table of independent events, and run descriptive and daily-activity analyses in R, using a fictional dataset with a few hidden problems to discover along the way.

## Quick start

1. Clone this repository.
2. Download the fictional dataset [here](https://www.dropbox.com/scl/fi/gcra5qbmm9r1u8vzozo8i/1_raw.zip?rlkey=assqz8lrwvtb5aogt6qz60udh&st=q0el3dcd&dl=0) and unzip it into `1_raw/` before running the scripts.
3. Open `camtrap-101.Rproj` so the working directory is this folder.
4. Install the R packages used by the scripts:
   ```r
   install.packages(c("camtrapR", "activity", "overlap",
                      "tidyverse", "sf", "ggspatial", "leaflet"))
   ```
   camtrapR also needs [ExifTool](https://exiftool.org/) installed on your system.
5. Run the scripts in order, **in the same R session**: see [Scripts](#scripts-run-order).

## About the dataset

> **For training only.** Fictional data: 5 stations on the south slope of Mt Merapi, Sleman, DIY. Coordinates are approximate; all images are drawings.

### Survey design

- **Setup:** 2–5 March 2026 · **Mid check:** 1–2 April · **Retrieval:** 1–4 May 2026
  - `Setup_date` is the day the camera was installed and started recording.
  - `Retrieval_date` is the day the camera was collected and removed.
- One camera per station (`cams_same_spot = TRUE` in the script has no effect here).
- Bushnell 3-shot bursts; empty (false) triggers are single shots.
- Photos only (JPG), no videos.
- Camera time zone: WIB = `"Asia/Jakarta"`.

### Stations

| StationID | CamID | Checks |
|-----------|-------|--------|
| ST001 | 179 | check01, check02 |
| ST002 | 265 | check01, check02 |
| ST003 | 341 | check01, check02 |
| ST004 | 438 | check01 only |
| ST005 | 526 | check01, check02 |

Image numbering restarts in each check folder.

### Species

Use these exact folder names when sorting:

`Leopard_cat`, `Common_palm_civet`, `Long-tailed_macaque`, `Barking_deer`, `Wild_boar`, `Javan_mongoose`, `Human`, `Empty` (plus `Unknown` while sorting).

## Repository contents

| Path | Description |
|------|-------------|
| `station_table.csv` | Station table, one row per camera: StationID, CamID, lon/lat (WGS84), elevation, habitat, setup/retrieval dates, `Problem1_from`/`Problem1_to`. **This is the file the scripts read.** |
| `stations_dummy.csv` | Identical copy of `station_table.csv` (original name). |
| `1_raw/` | SD card copies, Bushnell-style names (`IMAG0001.JPG` …). |
| `2_renamed/` | *Created by script 1:* unique file names (step 3). |
| `3_sorted/` | *Created by script 1:* files sorted into species folders. |
| `output/` | *Created by the scripts:* tables, plots, QC sheets. |
| `camtrap_01_data_management_id.R` | Script 1: organise, sort, record table. |
| `camtrap_02_analisis_deskriptif.R` | Script 2: species summary and maps. |
| `camtrap_03_analisis_aktivitas_harian.R` | Script 3: daily activity patterns. |
| `slides/` | Training slides (Rmd source, HTML and PDF). |

## Folder structure

```
1_raw/<StationID>/<CamID>/<check>/100EK113/IMAG0001.JPG
      e.g. 1_raw/ST001/179/check01/100EK113/IMAG0001.JPG

2_renamed/<StationID>/<CamID>/<StationID>_<CamID>_<check>_100EK113_IMAG0001.JPG

3_sorted/<StationID>/<CamID>/<Species>/<NN>/...
3_sorted/<StationID>/<CamID>/Empty/00/...
3_sorted/<StationID>/<CamID>/Unknown/...
```

- `NN` = number of individuals visible in the file: `01`, `02`, `03` …
- `Empty` uses `00` (0 individuals).
- `Unknown` has no `NN` folder.
- The record table column `n_indv` = the **largest** `NN` among the photos of one independent event.

## Scripts (run order)

### 1. `camtrap_01_data_management_id.R`

- Step 1: check raw folders
- Step 2: read station table
- Step 3: rename → `2_renamed/`
- Step 4: check date/time (4b flags records outside the setup period)
- Step 5: sort species → `3_sorted/`, 5% QC
- Step 6: `recordTable` (`minDeltaTime = 30`)

**Main output:** `output/record_table_independent.csv`

### 2. `camtrap_02_analisis_deskriptif.R`

Q1–Q5: species list, photos vs independent events, most/least recorded species, where species X (default `Barking_deer`) was found.

**Output:** `output/summary_per_spesies.csv`, `output/descriptive_plots/`

> Needs internet for the satellite basemap and interactive map.

### 3. `camtrap_03_analisis_aktivitas_harian.R`

Camera operation (trap-days), RAI per station and per species (step 1b), activity curves (species with ≥ 30 records), overlap plots, human activity.

**Output:** `output/rai_per_stasiun.csv`, `output/rai_per_spesies.csv`, `output/activity_plots/`

> Run in the **same R session** after script 1: it uses the objects `stations`, `has_problems` and `cams_same_spot` created there.

## Suggested exercises

- **A. Organise:** rename (script 1 step 3), fix the ST004 clock, sort into species folders `3_sorted/<StationID>/<CamID>/<Species>/` using the exact [species folder names](#species), then into number-of-individuals folders `<Species>/01/`, `02/`, `03/` …
- **B. `recordTable` + `cameraOperation`:** trap-days and RAI per species.
- **C. Activity:** Leopard cat vs Common palm civet (both nocturnal, high overlap); Leopard cat vs Long-tailed macaque (low overlap).
- **D. Detection history + occupancy for Barking deer.** Note: 5 sites is far too few for real inference; this is only to learn the steps (not yet scripted).

## For trainers

<details>
<summary><strong>Hidden problems to discover</strong> (spoilers)</summary>

1. **Repeated file names.** File names repeat between check01 and check02, so you must rename before merging. Script step 3 puts the check folder name into the new file name.
2. **ST003 outage.** ST003 stopped working 10–20 April 2026 (already in `Problem1_from`/`Problem1_to`).
3. **ST004 clock is 12 hours wrong (AM/PM error).** Clues:
   - the setup photo shows the phone clock 10:22 but the banner says 22:22 the previous day;
   - daytime images are stamped at night;
   - script step 4b flags a record before `Setup_date`.

   Fix on `2_renamed/`, **before sorting** (the code is commented out in step 4b):
   ```r
   ts <- data.frame(StationID = "ST004", CamID = "438",
                    timeshift = "0000:00:00 12:00:00", sign = "+")
   timeShiftImages(inDir = renamed_dir, timeShiftTable = ts,
                   stationCol = "StationID", cameraCol = "CamID",
                   hasCameraFolders = TRUE,
                   timeShiftColumn = "timeshift",
                   timeShiftSignColumn = "sign")
   ```
   Then remove the ExifTool backup files (`*_original`) and run step 4b again.

   > **Run the shift ONCE only:** running it twice adds 24 hours.
4. **Group species inflate photo counts.** Long-tailed macaque and Wild boar groups trigger the camera repeatedly, so compare raw photo counts with independent events (`minDeltaTime = 30`). Script 2, Q3 shows the ranking by events vs by photos.

</details>

<details>
<summary><strong>Expected independent events</strong> (<code>minDeltaTime = 30</code>, ST004 corrected)</summary>

| Species | ST001 | ST002 | ST003 | ST004 | ST005 | Total |
|---------|------:|------:|------:|------:|------:|------:|
| Leopard_cat | 32 | 20 | 19 | 14 | 37 | 122 |
| Long-tailed_macaque | 36 | 17 | 0 | 27 | 27 | 107 |
| Common_palm_civet | 29 | 29 | 12 | 0 | 24 | 94 |
| Barking_deer | 7 | 10 | 19 | 0 | 1 | 37 |
| Human | 5 | 4 | 6 | 9 | 8 | 32 |
| Wild_boar | 8 | 7 | 0 | 4 | 6 | 25 |
| Javan_mongoose | 1 | 6 | 5 | 3 | 0 | 15 |

Human is not in `expected_independent_events.csv`; its counts are from the current `output/record_table_independent.csv`.

</details>

## License

See [LICENSE](LICENSE).
