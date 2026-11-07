## Overview

The **EcoTrain Grid** is a global tessellation consisting of 800 grid cells used for spatial partitioning, indexing, and sampling of the [EcoTrain Sample Points](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-sample-points) and the [EcoTrain Training and Validation Dataset](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-training-and-validation-dataset). This grid ensures consistent spatial support for machine learning workflows and data distribution.

<p align="center">
<img width="960" height="473" alt="ecotrain_grid_v1_0_0_map_thumbnail" src="https://github.com/user-attachments/assets/340976c6-a5a5-4f3e-88c2-2138a8d6e46c" />
</p>


## Files included

The EcoTrain Grid is provided in three formats to ensure compatibility across different geospatial workflows:

- **`ecotrain_grid_v1_0_0.geojson`** — The 800-cell grid in GeoJSON format. Best for web-based GIS and Python environments.

- **`ecotrain_grid_v1_0_0.zip`** — The 800-cell grid in zipped ESRI Shapefile format. Best for desktop GIS software like ArcGIS or QGIS.

- **`ecotrain_grid_v1_0_0.parquet`** — The 800-cell grid in GeoParquet format. Best for cloud-native and large-scale analytical workflows (e.g. BigQuery, Google Earth Engine).

<br>
<p align="center">
  <a href="https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-downloads">
    <img src="https://img.shields.io/badge/Download_EcoTrain_Grid-446077?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xOSA5aC00VjNIOVY5SDVMMTIgMTZsNy03ek01IDE4djJoMTR2LTJINXoiLz48L3N2Zz4=" alt="Download EcoTrain Grid" width="350">
  </a>
</p>
<br>


## Data format and structure

### Format

* File formats: [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946), [ESRI Shapefile](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf), and [GeoParquet](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md).
* Coordinate reference system: WGS84 (EPSG:4326)
* Geometry type: `Polygon`


### Data dictionary

| Field name | Description                                  | Type    | Required | Format        | Constraint                   | Example |
| ---------- | -------------------------------------------- | ------- | -------- | ------------- | ---------------------------- | ------- |
| id         | Unique numeric identifier for each grid cell | Integer | Yes      |               | Unique within the dataset    | 516     |
| col_id     | Grid column identifier                       | String  | Yes      |               | Range: A–NN                  | KK      |
| row_id     | Grid row identifier                          | Integer | Yes      |               | Range: 0–20                  | 13      |
| grid_id    | Concatenated unique grid cell identifier     | String  | Yes      | col_id_row_id | Unique within the dataset    | KK_13   |


### Grid Identification System

The grid is organised into a matrix of 40 columns and 20 rows, creating 800 unique grid cells.

* Columns: Represented by letters from A through NN. The notation follows an alphabetical sequence: after reaching Z, the system continues with AA, BB, and so on.
* Rows: Represented by integers from 1 to 20.
* Grid cell ID: Each grid cell is identified by a unique string combining the column letter and row number (e.g., A_1, NN_20).


## Spatial coverage

Global coverage.


## Conventions

- Text fields are UTF-8 encoded.
- Coordinates are expressed in **decimal degrees**.
- Coordinate reference system is **WGS84 (EPSG:4326)**, as mandated by the GeoJSON specification ([RFC 7946, Section 4](https://datatracker.ietf.org/doc/html/rfc7946#section-4)).
- Latitude and longitude values are rounded to **6 decimal places**, as suggested by the GeoJSON specification ([RFC 7946, Section 11.2](https://datatracker.ietf.org/doc/html/rfc7946#section-11.2)).
- GeoJSON geometry arrays list longitude before latitude.
- GeoParquet geometries are stored as WKB, as suggested by the GeoParquet specification ([v1.1, section wkb](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#wkb)).
- GeoParquet files use Snappy compression.
- GeoParquet polygon rings follow counterclockwise winding order, as suggested by the GeoParquet specification ([v1.1, section orientation](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#orientation)).


## Glossary of Abbreviations

* GIS: Geographic Information System.
* WGS84: World Geodetic System 1984.
