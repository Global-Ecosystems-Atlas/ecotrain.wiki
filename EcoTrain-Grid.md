## Overview

The **EcoTrain Grid** is a global tessellation consisting of 800 grid cells used for spatial partitioning, indexing, and sampling of the **EcoTrain Sample** and the **[EcoTrain Training Dataset](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-training-dataset)**. This grid ensures consistent spatial support for machine learning workflows and data distribution.

<p align="center">
<img width="960" height="487" alt="ecotrain_global_grid_v1_0_0_map_thumbnail" src="https://github.com/user-attachments/assets/22feff15-4cff-48a7-b314-a75fb9c5b3b0" />
</p>


## Files included

The EcoTrain Grid is provided in three formats to ensure compatibility across different geospatial workflows:

* **`ecotrain_grid_v1_0_0.geojson`**
  The 800-cell grid in GeoJSON format. Best for web-based GIS and Python environments.

* **`ecotrain_grid_v1_0_0.zip`**
  The 800-cell grid in zipped ESRI Shapefile format. Best for desktop GIS software like ArcGIS or QGIS.

* **`ecotrain_grid_v1_0_0.parquet`**
  The 800-cell grid in GeoParquet format. Best for cloud-native and large-scale analytical workflows (e.g. BigQuery, Google Earth Engine).

<table align="center">
  <thead>
    <tr>
      <th colspan="3" align="center">
        EcoTrain Grid (v1.0.0 - latest)
      </th>
    </tr>
    <tr>
      <th align="center">GeoJSON</th>
      <th align="center">Shapefile</th>
      <th align="center">GeoParquet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="https://storage.googleapis.com/gea_training_validation_data_prod_distribution/ecotrain/foundation/grid/latest/grid.geojson">
          <img src="https://img.shields.io/badge/Download-brightgreen" alt="Download GeoJSON">
        </a>
      </td>
      <td align="center">
        <a href="https://storage.googleapis.com/gea_training_validation_data_prod_distribution/ecotrain/foundation/grid/latest/grid.zip">
          <img src="https://img.shields.io/badge/Download-brightgreen" alt="Download Shapefile">
        </a>
      </td>
      <td align="center">
        <a href="https://storage.googleapis.com/gea_training_validation_data_prod_distribution/ecotrain/foundation/grid/latest/grid.parquet">
          <img src="https://img.shields.io/badge/Download-brightgreen" alt="Download GeoParquet">
        </a>
      </td>
    </tr>
  </tbody>
</table>


## Data format and structure

### Format

* File formats: [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946), [ESRI Shapefile](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf), and [GeoParquet](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md).
* Coordinate reference system: WGS84 (EPSG:4326)
* Geometry type: `Polygon`
* Feature type: `FeatureCollection` (GeoJSON) / `Feature` (Shapefile) / `row` (GeoParquet)


### Data dictionary

| Field name                       | Description                                                                                                         | Type    | Required | Notes                                                           | Example                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------- | -------- | --------------------------------------------------------------- | --------------------------------------------- |
| id      | Unique numeric identifier for each grid cell | Integer | Yes      | Unique within the dataset                        | 516   |
| col_id  | Grid column identifier                       | String  | Yes      | Range: A-NN                                      | KK    |
| row_id  | Grid row identifier                          | Integer | Yes      | Range: 0-20                                      | 13    |
| grid_id | Concatenated unique grid cell identifier     | String  | Yes      | Unique within the dataset, format: col_id_row_id | KK_13 |


### Grid Identification System

The grid is organised into a matrix of 40 columns and 20 rows, creating 800 unique grid cells.

* Columns: Represented by letters from A through NN. The notation follows an alphabetical sequence: after reaching Z, the system continues with AA, BB, and so on.
* Rows: Represented by integers from 1 to 20.
* Grid cell ID: Each grid cell is identified by a unique string combining the column letter and row number (e.g., A_1, NN_20).


## Spatial coverage

Global coverage.


## Conventions

* Text fields are UTF-8 encoded across all formats.
* Coordinates are expressed in **decimal degrees**.
* Longitude precedes latitude in GeoJSON geometry arrays.
* Latitude and longitude values are truncated to a maximum of **6 decimal places**, as suggested by the GeoJSON specification ([RFC 7946, Section 11.2](https://datatracker.ietf.org/doc/html/rfc7946#section-11.2)).
* Spatial reference system is **WGS84 (EPSG:4326)**, as mandated by the GeoJSON specification ([RFC 7946, Section 4](https://datatracker.ietf.org/doc/html/rfc7946#section-4)).
* GeoParquet geometries are stored as WKB, as suggested by the GeoParquet specification ([v1.1, section wkb](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#wkb)).
* GeoParquet files use Snappy compression.
* Polygon rings follow counterclockwise winding order, as suggested by the GeoParquet specification ([v1.1, section orientation](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#orientation)).


## Glossary of Abbreviations

* GIS: Geographic Information System.
* GPS: Global Positioning System.
* WGS84: World Geodetic System 1984.
