# camtrap-101
Basic data management and analysis for wildlife camera traps

### CAMERA TRAP DATASET (for training only)
Fictional data. 5 stations on the south slope of Mt Merapi,
Sleman, DIY. Coordinates are approximate; all images are drawings.
Fictional data can be downloaded [here](https://www.dropbox.com/scl/fi/gcra5qbmm9r1u8vzozo8i/1_raw.zip?rlkey=assqz8lrwvtb5aogt6qz60udh&st=q0el3dcd&dl=0), please unzip it before run the script.

### CONTENTS  
  station_table.csv    station table, one row per camera: StationID, CamID,
                       lon/lat (WGS84), elevation, habitat, setup/retrieval
                       dates, Problem1_from/to. This is the file the scripts read.
  stations_dummy.csv   identical copy of station_table.csv (original name)
  1_raw/               SD card copies, Bushnell-style names (IMAG0001.JPG ...)
  2_renamed/           created by the script: unique file names (step 3)
  3_sorted/            created by the script: files sorted into species folders
  output/              created by the scripts: tables, plots, QC sheets
  camtrap_01_data_management_id.R          script 1 - organise, sort, record table
  camtrap_02_analisis_deskriptif.R         script 2 - species summary and maps
  camtrap_03_analisis_aktivitas_harian.R   script 3 - daily activity patterns
  Time zone of the cameras: WIB = "Asia/Jakarta"

### FOLDER STRUCTURE  
  1_raw/<StationID>/<CamID>/<check>/100EK113/IMAG0001.JPG
    e.g. 1_raw/ST001/179/check01/100EK113/IMAG0001.JPG
    ST001-ST003, ST005 have check01 + check02 (numbering restarts!)
    ST004 has check01 only
    Stations and cameras: ST001/179, ST002/265, ST003/341, ST004/438, ST005/526
  2_renamed/<StationID>/<CamID>/<StationID>_<CamID>_<check>_100EK113_IMAG0001.JPG
  3_sorted/<StationID>/<CamID>/<Species>/<NN>/...
    NN = number of individuals visible in the file: 01, 02, 03 ...
    Empty uses 00 (0 individuals): 3_sorted/<StationID>/<CamID>/Empty/00/...
    Unknown has no NN folder:      3_sorted/<StationID>/<CamID>/Unknown/...
    The record table column n_indv = the LARGEST NN among the photos of
    one independent event.

### SURVEY DESIGN  
  Setup 2-5 March 2026, mid check 1-2 April, retrieval 1-4 May 2026
    Setup_date is the day the camera was installed and started recording.
    Retrieval_date is the day the camera was collected and removed.
  One camera per station (cams_same_spot = TRUE in the script has no effect here)
  Bushnell 3-shot bursts; empty (false) triggers are single shots
  Photos only (JPG), no videos
  Species: Leopard cat, Common palm civet, Long-tailed macaque, Barking deer,
           Wild boar, Javan mongoose, Human, Empty

### RUN ORDER  
  Open cantrap-101.Rproj so the working directory is this folder.
  1. camtrap_01_data_management_id.R
       step 1  check raw folders        step 4  check date/time (4b flags
       step 2  read station table               records outside setup period)
       step 3  rename -> 2_renamed      step 5  sort species -> 3_sorted, 5% QC
                                        step 6  recordTable (minDeltaTime = 30)
       Main output: output/record_table_independent.csv
  2. camtrap_02_analisis_deskriptif.R
       Q1-Q5: species list, photos vs independent events, most/least
       recorded species, where species X (default Barking_deer) was found.
       Output: output/summary_per_spesies.csv, output/descriptive_plots/
       Needs internet for the satellite basemap and interactive map.
  3. camtrap_03_analisis_aktivitas_harian.R
       camera operation (trap-days), RAI per station and per species
       (step 1b), activity curves (species with >= 30 records), overlap
       plots, human activity.
       Output: output/rai_per_stasiun.csv, output/rai_per_spesies.csv,
               output/activity_plots/
       Run in the SAME R session after script 1: it uses the objects
       stations, has_problems and cams_same_spot created there.

### HIDDEN PROBLEMS TO DISCOVER   
  1. File names repeat between check01 and check02 -> must rename before
     merging. Script step 3 puts the check folder name into the new file name.
  2. ST003 stopped working 10-20 April 2026 (already in Problem1_from/to).
  3. ST004 clock is 12 hours wrong (AM/PM error). Clues: the setup photo shows
     the phone clock 10:22 but the banner says 22:22 the previous day; daytime
     images are stamped at night; script step 4b flags a record before
     Setup_date.
     Fix (on 2_renamed, BEFORE sorting; code is commented out in step 4b):
       ts <- data.frame(StationID = "ST004", CamID = "438",
                        timeshift = "0000:00:00 12:00:00", sign = "+")
       timeShiftImages(inDir = renamed_dir, timeShiftTable = ts,
                       stationCol = "StationID", cameraCol = "CamID",
                       hasCameraFolders = TRUE,
                       timeShiftColumn = "timeshift",
                       timeShiftSignColumn = "sign")
     Then remove the ExifTool backup files (*_original) and run step 4b again.
     Run the shift ONCE only - running it twice adds 24 hours.
  4. Long-tailed macaque and Wild boar groups trigger the camera repeatedly
     -> compare raw photo counts with independent events (minDeltaTime = 30).
     Script 2, Q3 shows the ranking by events vs by photos.

### SUGGESTED EXERCISES  
  A. Organise: rename (script 1 step 3), fix ST004 clock, sort into species
     folders 3_sorted/<StationID>/<CamID>/<Species>/ using the exact folder
     names Leopard_cat, Common_palm_civet, Long-tailed_macaque, Barking_deer,
     Wild_boar, Javan_mongoose, Human, Empty (plus Unknown while sorting),
     then into number-of-individuals folders <Species>/01/, 02/, 03/ ...
  B. recordTable + cameraOperation: trap-days and RAI per species
  C. Activity: Leopard cat vs Common palm civet (both nocturnal, high overlap),
     Leopard cat vs Long-tailed macaque (low overlap)
  D. Detection history + occupancy for Barking deer (note: 5 sites is far too
     few for real inference - it is only to learn the steps; not yet scripted)

### EXPECTED INDEPENDENT EVENTS (minDeltaTime = 30, ST004 corrected)  
  Species               ST001 ST002 ST003 ST004 ST005  Total
  Leopard_cat              32    20    19    14    37    122
  Long-tailed_macaque      36    17     0    27    27    107
  Common_palm_civet        29    29    12     0    24     94
  Barking_deer              7    10    19     0     1     37
  Human                     5     4     6     9     8     32
  Wild_boar                 8     7     0     4     6     25
  Javan_mongoose            1     6     5     3     0     15
  (Human is not in expected_independent_events.csv; counts are from the
   current output/record_table_independent.csv)
