# Monthly Land Surface Temperature (LST) and Urban Heat Island (UHI) Dashboard

**Location:** Birmingham and surrounding Jefferson and Shelby Counties, Alabama  
**Temporal coverage:** January–December 2025 (monthly)  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/birmingham-lst-uhi-dashboard/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize monthly **Land Surface Temperature (LST)** and spatial surface-temperature anomalies across the Birmingham study area. It supports exploration of seasonal and spatial thermal patterns using MODIS daytime land-surface observations.

**Interpretation of published UHI files:** The existing downloadable rasters labelled “UHI” represent a monthly **regional LST anomaly** (pixel LST minus a monthly study-region reference mean), rather than an urban-minus-rural surface heat island contrast. The filenames and dashboard label are retained for continuity.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
layers/          Spatial layers and web map data
resources/       Supporting libraries and web resources
styles/          Stylesheets
webfonts/         Font resources
dataset/         Processed and downloadable data products
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/birmingham-lst-uhi-dashboard/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Monthly daytime land surface temperature (LST) rasters
- Monthly regional LST anomaly rasters (labelled UHI in the dashboard and filenames)
- Birmingham study-area boundary and supporting basemaps

## Data Sources

- [MODIS Land Surface Temperature and Emissivity Daily L3 Global 1 km (MOD11A1)](https://search.earthdata.nasa.gov/search?q=MOD11A1) — daytime land surface temperature observations; NASA data via the distributed Earth observation archive.
- County boundaries for Jefferson and Shelby Counties, Alabama — study-region delineation.

The technical documentation also describes a separate rural-reference workflow using MOD11A1 Collection 6.1, 2025 Annual National Land Cover Database (NLCD) and TIGER/2018/Counties.

## Processed Datasets

| Product | Coverage / units |
| --- | --- |
| [Monthly LST rasters](dataset/LST_rasters/2025/) | 12 monthly GeoTIFFs; °C |
| [Monthly UHI-labelled rasters](dataset/UHI_rasters/2025/) | 12 monthly regional LST anomaly GeoTIFFs; °C temperature difference |

Nominal source resolution is 1 km. The downloaded January and July 2025 LST and UHI pairs were verified as single-band, uncompressed Float32 GeoTIFFs (112 columns × 93 rows) in WGS 84 (EPSG:4326), with approximately 0.00898315° cells and a declared NoData value of approximately −3.402823466 × 10³⁸. These checks apply to the sampled files; inspect corresponding metadata for other months.

## Methodology Summary

The published workflow calculates monthly averages of valid daily MODIS daytime LST observations and subtracts a study-region monthly reference mean.

**Published regional LST anomaly:** UHI-labelled value = monthly pixel LST − monthly regional reference mean LST.

- Positive values: warmer than the monthly regional reference.
- Negative values: cooler than the monthly regional reference.
- Values near zero: similar to the reference.

The sampled January and July raster pairs have matching valid-pixel coverage and mean anomaly values near zero, consistent with the regional-reference interpretation.

**Rural-reference workflow:** The technical documentation separately describes a method using quality-screened MODIS Collection 6.1 data, NLCD-derived urban/rural masks, a monthly rural mean reference and gap filling to generate an urban-pixel UHI indicator. Interpret each product using its corresponding reference definition; the existing regional-anomaly files use the definition above.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- Daytime satellite LST measures land-surface temperature, not near-surface air temperature or individual heat exposure.
- Cloud cover, quality screening, unequal clear-sky observations and nominal 1 km spatial resolution may affect monthly comparisons and local temperature patterns.
- The regional anomaly depends on the reference area and valid-pixel mask. It is not a direct urban-minus-rural contrast and should not be interpreted as one.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Acknowledge NASA MODIS/MOD11A1 and the relevant data and boundary providers; consult product metadata and source-specific reuse terms. If using the separately documented NLCD-based rural-reference workflow, also cite the appropriate NLCD and TIGER products.

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

**Versioning:** For reproducible use, record the Git commit or release associated with the data and software used, and cite the archived release identifier or DOI when applicable.

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930
