# Monthly Land Surface Temperature (LST) and Urban Heat Island (UHI) Dashboard

**Location:** Birmingham and surrounding Jefferson and Shelby Counties, Alabama  
**Temporal coverage:** January–December 2025 (monthly)  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/birmingham-lst-uhi-dashboard/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize monthly **Land Surface Temperature (LST)** and rural-referenced surface urban heat island (SUHI) patterns across the Birmingham study area. It supports exploration of seasonal and spatial thermal patterns using MODIS daytime land-surface observations.

**Interpretation of published UHI files:** The downloadable rasters labelled “UHI” represent the monthly temperature difference between each eligible urban pixel and the mean monthly LST of predominantly rural pixels within the study area. This rural-referenced indicator is not an anomaly relative to the overall study-region mean or a single urban-minus-rural mean contrast.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
layers/          Spatial layers and web map data
resources/       Supporting libraries and web resources
styles/          Stylesheets
webfonts/        Font resources
dataset/         Processed and downloadable data products
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/birmingham-lst-uhi-dashboard/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Monthly daytime land surface temperature (LST) rasters
- Monthly rural-referenced surface UHI rasters for predominantly urban pixels
- Birmingham study-area boundary and supporting basemaps

## Data Sources

- [MODIS Land Surface Temperature and Emissivity Daily L3 Global 1 km (MOD11A1)](https://search.earthdata.nasa.gov/search?q=MOD11A1), Collection 6.1 — daytime land surface temperature and quality-control observations (LST_Day_1km and QC_Day).
- 2025 Annual National Land Cover Database (NLCD), 30 m — urban and rural land-cover classification.
- TIGER/2018/Counties — Jefferson and Shelby County boundaries (GEOIDs 01073 and 01117), Alabama, for study-region delineation.

## Processed Datasets

| Product | Coverage / units |
| --- | --- |
| [Monthly LST rasters](dataset/LST_rasters/2025/) | 12 monthly GeoTIFFs; °C |
| [Monthly UHI rasters](dataset/UHI_rasters/2025/) | 12 monthly rural-referenced surface UHI GeoTIFFs; °C temperature difference |

Nominal source resolution is 1 km. The downloaded January, May and July 2025 LST and UHI raster pairs were verified as readable, single-band Float32 GeoTIFFs (112 columns × 93 rows) in WGS 84 (EPSG:4326), with approximately 0.00898315° cells, LZW compression and a declared NoData value of −9999. These checks apply to the six sampled files; inspect corresponding metadata for other months.

## Methodology Summary

The published workflow selects daily MODIS Collection 6.1 daytime LST observations that pass the documented digital-number and quality-control criteria, converts valid observations to °C and calculates their arithmetic mean for each calendar month. Missing or rejected observations do not enter the monthly mean.

The 2025 Annual NLCD land-cover classes are aggregated to the native MODIS grid using area-overlap-weighted fractions. Pixels with at least 50% developed land are classified as urban; non-urban pixels with more than 50% selected rural land-cover classes are classified as rural. The fixed rural mask is used to calculate an unweighted monthly mean of observed rural LST, requiring at least 20 valid rural pixels. Missing monthly LST pixels are estimated, where possible, with circular neighborhood means of radius 1, 3 and 5 native pixels, in that order, after calculating the rural reference mean.

**Published rural-referenced surface UHI:** UHI = monthly urban pixel LST − monthly observed rural reference mean LST.

- Positive values: warmer than the monthly rural reference.
- Negative values: cooler than the monthly rural reference.
- Values near zero: similar to the monthly rural reference.

Non-urban pixels, unresolved missing values and months failing the minimum rural-pixel requirement are masked in the UHI product. The numerical outputs are exported in EPSG:4326 at nominal 1,000 m scale.

### Computational Verification and Data Quality

The sampled January, May and July 2025 LST/UHI pairs each contained 6,247 valid LST pixels and 1,399 valid UHI pixels. Across overlapping valid cells, the LST minus UHI difference was constant within floating-point precision (5.370, 23.678 and 28.222 °C, respectively), consistent with monthly reference subtraction. These checks assess internal arithmetic and raster consistency, not independent verification of surface-temperature accuracy or the rural mask.

The technical documentation specifies the quality-screening criteria, valid-observation counts, completeness and spatial-estimation diagnostics.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- Daytime satellite LST measures land-surface temperature, not near-surface air temperature or individual heat exposure.
- Cloud cover, quality screening, unequal clear-sky observations and nominal 1 km spatial resolution may affect monthly comparisons and local temperature patterns.
- The rural-referenced surface UHI depends on the study-area boundary, rural classification, land-cover thresholds and available valid rural observations. It is a pixel-level measure of surface thermal contrast, not a measure of personal heat exposure.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Acknowledge NASA MODIS/MOD11A1, the relevant NLCD and TIGER data products and the original data and boundary providers; consult product metadata and source-specific reuse terms.

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930
