# NYPD Shooting Incident Data Analysis

## Project Overview

This repository contains a comprehensive analysis of the NYPD Shooting Incident Data (Historic) as part of a Master of Data Science coursework. The analysis explores patterns in shooting incidents across New York City from 2006 to the present.

## Files in This Repository

- **NYPD_Shooting_Incident.rmd**: Alternative analysis version
- **NYPD_Shooting_Incident.pdf**: PDF version of the report
- **NYPD_Shooting_Incident_Data__Historic_.csv**: Source dataset

## How to Reproduce This Analysis

### Prerequisites
```r
# Required R packages
install.packages(c(
  "readr", "dplyr", "tidyr", "ggplot2", "lubridate",
  "scales", "stringr", "forcats", "knitr", "gridExtra",
  "corrplot", "viridis", "RColorBrewer"
))
```

### Running the Analysis
1. Ensure the CSV data file is in the working directory
2. Open `NYPD_SHOOTING_INCIDENT_v2.rmd` in RStudio
3. Click "Knit" to generate the HTML report

### Command Line
```bash
Rscript -e "rmarkdown::render('NYPD_SHOOTING_INCIDENT_v2.rmd')"
```

## Data Source

- **Dataset**: NYPD Shooting Incident Data (Historic)
- **Source**: NYC Open Data
- **URL**: https://data.cityofnewyork.us/Public-Safety/NYPD-Shooting-Incident-Data-Historic-/833y-fsy8
- **Update Frequency**: Regularly updated by NYPD

