# ERA5 Data Download for Ethiopia (2001–2023)

## Overview

This repository provides Python code for downloading ERA5 reanalysis data for Ethiopia from 2001 to 2023 using the Copernicus Climate Data Store (CDS) API. The downloaded data can be used for meteorological, hydrological, climate, and machine learning applications.

## Prerequisites

### 1. Create a CDS Account

The first step is to create a free account on the Copernicus Climate Data Store (CDS):

https://cds.climate.copernicus.eu

After registration, CDS will provide your personal API credentials. These credentials allow Python scripts and Linux commands to access and download ERA5 data automatically.

You will receive information similar to:

```text
url: https://cds.climate.copernicus.eu/api
key: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### 2. Configure the CDS API

Create a new file named:

```text
.cdsapirc
```

and save it in your home directory or working directory.

The file should contain:

```text
url: https://cds.climate.copernicus.eu/api
key: your-personal-api-key
```

Python will automatically read these credentials when executing CDS API requests.

## ERA5 Variables Downloaded

The following ERA5 variables are downloaded:

* 2m_temperature
* 2m_dewpoint_temperature
* surface_pressure
* 10m_u_component_of_wind
* 10m_v_component_of_wind



## Download Strategy

The study period covers 2001–2023 over Ethiopia.

Because the requested dataset is too large to be downloaded in a single CDS request, the data are downloaded one year at a time. After downloading all annual files, they are merged into a single dataset covering the entire period from 2001 to 2023.

This approach:

* Avoids CDS request-size limitations.
* Improves download reliability.
* Simplifies data management and troubleshooting.

## Workflow

1. Create a CDS account.
2. Configure the `.cdsapirc` file.
3. Run the Python script to download ERA5 data year by year.
4. Verify downloaded NetCDF files.
5. Merge annual files into a single dataset.
6. Extract data for the study area (e.g., Ethiopia or Arba Minch).
7. Perform further analysis or machine learning applications.

## Output

The workflow produces:

* Annual ERA5 NetCDF files.
* A merged ERA5 dataset covering 2001–2023.
* Ready-to-use data for climate, weather, hydrological, and machine learning studies.

## Author

Israel Gebresilasie Kimo

Faculty of Meteorology and Hydrology
Water Technology Institute
Arba Minch University, Ethiopia
