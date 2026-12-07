# Assessing the Reliability of Road User Volume Counts in Toronto, Canada

This study evaluated the level of agreement and reliability between car, pedestrian, and cyclist volumes recorded by temporary turning movement counts (T-TMC) and permanent Miovision cameras in Toronto, and whether patterns differ by by region, time of day, and day of week.

------------------------------------------------------------------------

# Data and Workflow

This document describes the data sources and the order in which the scripts are run, from the raw counts to the final analysis.

## Workflow at a glance

```         
1- TMC_Multiple_Observation.Rmd
        │
        ▼
ArcGIS spatial matching (TMC vs. Miovision Data.aprx)
        │
        ├──────────────────────────────┐
        ▼                              ▼
2- Miovision_for_TMC.Rmd        3- TMC_Reformatted.Rmd
        │                              │
        └──────────────┬───────────────┘
                       ▼
        4- Location_Time_CombinedData.Rmd
                       │
                       ▼
        5- TTMC_vs_ Miovision.Rmd   (analysis)
```

------------------------------------------------------------------------

## Data access {#data-access}

### Temporary turning movement counts (T-TMC)

The T-TMC data are publicly available from the City of Toronto Open Data portal:

**Traffic Volumes at Intersections for All Modes** <https://open.toronto.ca/dataset/traffic-volumes-at-intersections-for-all-modes/>

The two raw files used in this study are also provided in this repository, in `Datasets/TTMC/`:

| File                     | Content                    |
|--------------------------|----------------------------|
| `raw-data-2010-2019.csv` | T-TMC counts, 2010 to 2019 |
| `raw-data-2020-2029.csv` | T-TMC counts, 2020 to 2029 |

### Miovision data

The Miovision data were shared privately by the City of Toronto and **cannot be redistributed** in this repository.

To replicate the full analysis, please contact the City of Toronto, **Transportation Data & Analytics division**, and request access to the Miovision data. Files that depend on these data are listed below.

### Other input files

| File | Description | Availability |
|------------------------|------------------------|------------------------|
| `intersections.csv` | Miovision intersection locations | Private (Miovision data; see above) |
| `miovision_tmu_tmc.csv` | Miovision counts | Private (see above) |
| `location_info.xlsx`, `location_info1.xlsx` | [Describe: e.g., location identifiers and coordinates used for matching] | [Public / Private] |

------------------------------------------------------------------------

## Step-by-step workflow

### Step 1: T-TMC data preparation

**Script:** `1- TMC_Multiple_Observation.Rmd`

**Inputs:** `raw-data-2010-2019.csv`, `raw-data-2020-2029.csv`

**What it does:** - Merges the two raw files into one T-TMC dataset covering 2010 to 2029 - Filters to dates from 2019-01-01 to 2024-05-20 - Filters to locations with multiple days of observations

**Outputs:** - `TMC_2019_2024.csv` - `TMC_Multiple_Observation.csv`

*This step uses public data only and can be run without the Miovision files.*

------------------------------------------------------------------------

### Step 2: Spatial matching in ArcGIS

**Project file:** `TMC vs. Miovision Data.aprx` (ArcGIS Pro)

**Inputs:** `TMC_Multiple_Observation.csv`, `intersections.csv`

**What it does:** Plots the T-TMC and Miovision locations and pairs each Miovision intersection with the nearest T-TMC location, using the Join Features tool:

| Setting              | Value                          |
|----------------------|--------------------------------|
| Target layer         | `intersections.csv`            |
| Join layer           | `TMC_Multiple_Observation.csv` |
| Output dataset       | `TMC_vs_Miovision_Locations`   |
| Join operation       | Join one to one                |
| Spatial relationship | Planar Near                    |
| Near distance        | 25 meters                      |

**Output:** `TMC_vs_Miovision_Locations`, the list of matched T-TMC and Miovision locations used in Steps 3 and 4.

*This step is manual and is not part of the R scripts.*

------------------------------------------------------------------------

### Step 3: Miovision reformatting

**Script:** `2- Miovision_for_TMC.Rmd`

**Inputs:** `miovision_tmu_tmc.csv`, the matched locations from Step 2

**What it does:** - Filters the Miovision data to the camera locations identified in ArcGIS - Reformats the Miovision data to match the structure of the T-TMC data - Adds geographic information for both the Miovision and the corresponding T-TMC locations

**Output:** `miovision_for_TMC.csv`

*Requires the private Miovision data.*

------------------------------------------------------------------------

### Step 4: T-TMC reformatting

**Script:** `3- TMC_Reformatted.Rmd`

**Inputs:** `TMC_Multiple_Observation.csv`, the matched locations from Step 2, `location_info.xlsx`, `location_info1.xlsx`

**What it does:** - Filters the T-TMC data to the camera locations identified in ArcGIS - Reformats the T-TMC data to keep the structure consistent with the Miovision data - Adds geographic information for both the Miovision and the corresponding T-TMC locations

**Output:** `TMC_Reformatted.csv`

*Requires the matched locations from Step 2, which depend on the Miovision intersection file.*

------------------------------------------------------------------------

### Step 5: Combining the datasets

**Script:** `4- Location_Time_CombinedData.Rmd`

**Inputs:** `miovision_for_TMC.csv`, `TMC_Reformatted.csv`

**What it does:** - Merges the Miovision and T-TMC data - Keeps only observations present in both datasets for the same location and time, so the two counters can be compared

**Outputs:** - `Location_CombinedData.csv` (all merged records) - `Location_Time_CombinedData.csv` (matched records, used in the analysis)

------------------------------------------------------------------------

### Step 6: Analysis

**Script:** `5- TTMC_vs_ Miovision.Rmd`

**Input:** `Location_Time_CombinedData.csv`

**What it does:** Runs the full comparison of T-TMC and Miovision counts (Bland-Altman analysis, intraclass correlation coefficients, stratified analyses, and figures and tables).

------------------------------------------------------------------------

## What can be reproduced with public data only

| Steps | Can be run with public data? |
|------------------------------------|------------------------------------|
| 1 | Yes |
| 2 to 6 | No. These need the Miovision data, available from the City of Toronto Transportation Data & Analytics division |

------------------------------------------------------------------------

## Notes

- Paths in the scripts may point to a local folder. Update them to your own project folder before running.
- Run the scripts in the order shown above. Each step reads files created by the previous step.

------------------------------------------------------------------------

**Software:** RStudio (version 4.6.2)

------------------------------------------------------------------------

## Contact

Omid Sadrmanesh [omid.sadrmanesh\@mail.utoronto.ca](mailto:omid.sadrmanesh@mail.utoronto.ca){.email}
