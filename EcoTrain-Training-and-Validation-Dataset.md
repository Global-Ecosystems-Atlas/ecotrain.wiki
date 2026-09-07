## Overview

The **EcoTrain Training and Validation Dataset** consists of three vector datasets representing **Ecosystem Functional Group (EFG)** training data as defined in the **[IUCN Global Ecosystem Typology (GET)](https://global-ecosystems.org)**. These datasets are designed for use in Earth observation, spatial modelling, and machine learning workflows.

### Definitions

* **Training dataset**: A collection of labeled data used to train, calibrate, or validate models.
* **Training sample (data point)**: An individual labeled observation within a training dataset, associated with a specific geographic location and interpretation metadata.

A training sample combines a **geometry** (its location) with a set of **properties** (its attributes). The term used to describe this geometry/properties combination differs by file format — a _Feature_ in GeoJSON, a _Record_ in Shapefile, and so on. To avoid confusion across formats, this document uses **training sample** as the generic, format-independent term throughout.

<p align="center">
<img width="960" height="487" alt="ecotrain_training_data_v0_1_8_map_thumbnail" src="https://github.com/user-attachments/assets/2bf01298-3c70-42b9-95a8-f9d34863c91b" />
</p>


## Files included

The EcoTrain Training and Validation Dataset is provided in four formats to ensure compatibility across different geospatial workflows: **GeoJSON**, **zipped ESRI Shapefile**, **GeoParquet**, and **CSV**. Three spatial supports are provided, sharing an identical attribute schema and differing only by geometry representation:

* **`ecotrain_pts`** Point geometry at the reference GPS location
* **`ecotrain_10m`** Square polygon (10 m x 10 m) centred on the reference GPS location
* **`ecotrain_100m`** Square polygon (100 m x 100 m) centred on the reference GPS location

> Since the CSV format does not natively support geometry data, geometries are represented using the Well-Known Text (WKT) format in the `geometry` column.

<table align="center">
  <thead>
    <tr>
      <th colspan="4" align="center">
        EcoTrain Training Dataset (v0.1.8 - latest)
      </th>
    </tr>
    <tr>
      <th></th>
      <th align="center">Points</th>
      <th align="center">Polygons 10 m</th>
      <th align="center">Polygons 100 m</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        GeoJSON
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
    </tr>
    <tr>
      <td align="center">
        Shapefile
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
    </tr>
    <tr>
      <td align="center">
        GeoParquet
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
    </tr>
    <tr>
      <td align="center">
        CSV
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
      <td align="center">
        -
      </td>
    </tr>
  </tbody>
</table>


## Data format and structure

### Format

* File formats: [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946), [ESRI Shapefile](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf), [GeoParquet](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md), and CSV.
* Coordinate reference system: WGS84 (EPSG:4326)
* Geometry type:
  * `Point` (`ecotrain_pts`)
  * `Polygon` (`ecotrain_10m`)
  * `Polygon` (`ecotrain_100m`)


### Data dictionary

| Field name                       | Description                                                                                                         | Type    | Required | Notes                                                           | Example                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------- | -------- | --------------------------------------------------------------- | --------------------------------------------- |
| latitude                            | Latitude of the reference GPS location                                                                              | Float   | Yes      | Decimal degrees, truncated to 6 decimal places                  | -19.169063                                    |
| longitude                           | Longitude of the reference GPS location                                                                             | Float   | Yes      | Decimal degrees, truncated to 6 decimal places                  | 146.846677                                    |
| annotation_date                     | Most recent date on which the training sample was evaluated                                                         | Date    | Yes      | Format: YYYY-MM-DD                                              | 2025-07-14                                    |
| sample_id                           | Unique identifier for each training sample                                                                          | Integer | Yes      | Globally unique within the dataset                              | 38167                                         |
| grid_id                             | Identifier of the EcoTrain grid cell containing the training sample                                                | String  | Yes      | —                                                               | KK_13                                         |
| dataset_id                          | Identifier of the training dataset from which the training sample originates                                        | String  | Yes      | —                                                               | ecotrain_training_data                        |
| data_provider                       | Organisation or project providing the training sample                                                               | String  | Yes      | —                                                               | Global Ecosystems Atlas                       |
| data_producer                       | Group responsible for producing the training sample                                                                 | String  | Yes      | —                                                               | JCU Global Ecology Lab                        |
| method                              | Method used to acquire or interpret the training sample                                                             | String  | Yes      | Allowed values: `Satellite imagery`, `Fieldwork`                | Satellite imagery                             |
| sample_type                         | Sampling strategy used to define the location of the training sample                                                | String  | Yes      | Allowed values: `Stratified`, `Interactive`                     | Interactive                                   |
| get_version                         | Version of the IUCN Global Ecosystem Typology (GET) in which the training sample was assessed                       | String  | Yes      | Format: `vX.Y`                                                  | v2.1                                          |
| interpreter_name                    | Name of the analyst who interpreted or collected the training sample                                                | String  | Yes      | —                                                               | Frankie                                       |
| reviewer_name                       | Name of the analyst who provided an independent review, if applicable                                               | String  | No       | Null if not reviewed                                            | —                                             |
| valid_start_date                    | Start date from which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample | Date    | Yes      | Format: YYYY-MM-DD                                              | 2025-01-01                                    |
| valid_end_date                      | End date from which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample   | Date    | Yes      | Format: YYYY-MM-DD                                              | 2025-12-31                                    |
| get_efg_code_dominant_10m           | Code of the dominant EFG within a 10 m box centered on the reference location                                       | String  | Yes      | EFG code as defined in GET, format: RealmBiome.EFG              | T1.2                                          |
| get_efg_name_dominant_10m           | Name of the dominant EFG within a 10 m box centered on the reference location                                       | String  | Yes      | EFG name as defined in GET                                      | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_10m         | Name of the dominant biome within a 10 m box centered on the reference location                                     | String  | Yes      | Biome name as defined in GET                                    | Tropical-subtropical forests biome            |
| get_realm_name_dominant_10m         | Name of the dominant realm within a 10 m box centered on the reference location                                     | String  | Yes      | Realm name as defined in GET                                    | Terrestrial                                   |
| homogeneity_estimate_dominant_10m   | Percentage area covered by the dominant EFG within the 10 m box centered on the reference location                  | Integer | Yes      | Range: 0-100                                                    | 100                                           |
| get_efg_code_dominant_100m          | Code of the dominant EFG within a 100 m box centered on the reference location                                      | String  | Yes      | EFG code as defined in GET, format: RealmBiome.EFG              | T1.2                                          |
| get_efg_name_dominant_100m          | Name of the dominant EFG within a 100 m box centered on the reference location                                      | String  | Yes      | EFG name as defined in GET                                      | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_100m        | Name of the dominant biome within a 100 m box centered on the reference location                                    | String  | Yes      | Biome name as defined in GET                                    | Tropical-subtropical forests biome            |
| get_realm_name_dominant_100m        | Name of the dominant realm within a 100 m box centered on the reference location                                    | String  | Yes      | Realm name as defined in GET                                    | Terrestrial                                   |
| homogeneity_estimate_dominant_100m  | Percentage area covered by the dominant EFG within the 100 m box centered on the reference location                 | Integer | Yes      | Range: 0-100                                                    | 90                                            |
| confidence_level_dominant           | Confidence level in the assessment of the dominant EFG and its homogeneity at the 10 m and 100 m scales             | Integer | Yes      | Scale 1-5 (very low → very high)                                | 3                                             |
| get_efg_code_secondary_10m          | Code of the secondary EFG within a 10 m box centered on the reference location, if present                          | String  | Yes      | EFG code as defined in GET, format: RealmBiome.EFG              | —                                             |
| get_efg_name_secondary_10m          | Name of the secondary EFG within a 10 m box centered on the reference location                                      | String  | Yes      | EFG name as defined in GET                                      | —                                             |
| get_biome_name_secondary_10m        | Name of the secondary biome within a 10 m box centered on the reference location                                    | String  | Yes      | Biome name as defined in GET                                    | —                                             |
| get_realm_name_secondary_10m        | Name of the secondary realm within a 10 m box centered on the reference location                                    | String  | Yes      | Realm name as defined in GET                                    | —                                             |
| homogeneity_estimate_secondary_10m  | Percentage area covered by the secondary EFG within the 10 m box centered on the reference location                 | Integer | Yes      | Range: 0-100                                                    | —                                             |
| get_efg_code_secondary_100m         | Code of the secondary EFG within a 100 m box centered on the reference location, if present                         | String  | Yes      | EFG code as defined in GET, format: RealmBiome.EFG              | T7.4                                          |
| get_efg_name_secondary_100m         | Name of the secondary EFG within a 100 m box centered on the reference location                                     | String  | Yes      | EFG name as defined in GET                                      | Urban and industrial ecosystems               |
| get_biome_name_secondary_100m       | Name of the secondary biome within a 100 m box centered on the reference location                                   | String  | Yes      | Biome name as defined in GET                                    | Intensive land-use biome                      |
| get_realm_name_secondary_100m       | Name of the secondary realm within a 100 m box centered on the reference location                                   | String  | Yes      | Realm name as defined in GET                                    | Terrestrial                                   |
| homogeneity_estimate_secondary_100m | Percentage area covered by the secondary EFG within the 100 m box centered on the reference location                | Integer | Yes      | Range: 0-100                                                    | 10                                            |
| confidence_level_secondary          | Confidence level in the assessment of the secondary EFG and its homogeneity at the 10 m and 100 m scales            | Integer | Yes      | Scale 1-5 (very low → very high)                                | 5                                             |
| interpreter_comment                 | Analyst comment providing additional context for the training sample                                                | String  | Yes      | Free text                                                       | Vine thicket along Nelly Bay Road             |
| reviewer_comment                    | Reviewer comment providing additional context or feedback                                                           | String  | No       | Free text                                                       | —                                             |
| get_efg_pixel_val_dominant_10m      | Standard numeric pixel value for dominant EFG at 10 m                                                               | Integer | Yes      | Range: 0-255                                                    | 2                                             |
| get_biome_pixel_val_dominant_10m    | Standard numeric pixel value for dominant biome at 10 m                                                             | Integer | Yes      | Range: 0-25                                                     | 1                                             |
| get_realm_pixel_val_dominant_10m    | Standard numeric pixel value for dominant realm at 10 m                                                             | Integer | Yes      | Range: 0-10                                                     | 1                                             |
| get_efg_pixel_val_dominant_100m     | Standard numeric pixel value for dominant EFG at 100 m                                                              | Integer | Yes      | Range: 0-255                                                    | 2                                             |
| get_biome_pixel_val_dominant_100m   | Standard numeric pixel value for dominant biome at 100 m                                                            | Integer | Yes      | Range: 0-25                                                     | 1                                             |
| get_realm_pixel_val_dominant_100m   | Standard numeric pixel value for dominant realm at 100 m                                                            | Integer | Yes      | Range: 0-10                                                     | 1                                             |
| get_efg_pixel_val_secondary_10m     | Standard numeric pixel value for secondary EFG at 10 m                                                              | Integer | Yes      | Range: 0-255                                                    | 0                                             |
| get_biome_pixel_val_secondary_10m   | Standard numeric pixel value for secondary biome at 10 m                                                            | Integer | Yes      | Range: 0-25                                                     | 0                                             |
| get_realm_pixel_val_secondary_10m   | Standard numeric pixel value for secondary realm at 10 m                                                            | Integer | Yes      | Range: 0-10                                                     | 0                                             |
| get_efg_pixel_val_secondary_100m    | Standard numeric pixel value for secondary EFG at 100 m                                                             | Integer | Yes      | Range: 0-255                                                    | 49                                            |
| get_biome_pixel_val_secondary_100m  | Standard numeric pixel value for secondary biome at 100 m                                                           | Integer | Yes      | Range: 0-25                                                     | 7                                             |
| get_realm_pixel_val_secondary_100m  | Standard numeric pixel value for secondary realm at 100 m                                                           | Integer | Yes      | Range: 0-10                                                     | 1                                             |


## Temporal coverage

Observation period: **2025-01-01** until present


## Spatial coverage

Global coverage across terrestrial, marine, freshwater, and subterranean realms.


## Known Limitations

### Ecosystem Functional Group (EFG) coverage

The EcoTrain Training and Validation dataset contains Ecosystem Functional Groups (EFGs) as defined in the IUCN Global Ecosystem Typology, with most training samples acquired through satellite imagery interpretation. However, coverage across all EFGs is not exhaustive, for two main reasons:

1. **Some EFGs are underrepresented** due to their inherently rare occurrence in nature:
   - SM1.2 Anchialine pools
   - F2.8 Artesian springs and oases
   - F2.9 Geothermal pools and wetlands
   - M4.1 Submerged artificial structures

2. **Some EFGs, biomes, or realms are not represented at all**, since their physical nature makes them impossible to detect using satellite imagery:
   - S Subterranean realm
   - SF Subterranean-Freshwater realm
   - SM Subterranean-Marine realm
   - M2 Pelagic ocean waters biome
   - M3 Deep sea floors biome
   - F2.10 Subglacial lakes

  > The one exception is SM1.2 Anchialine pools. Unlike the other entries in this list, the pool itself can sometimes be visible in satellite imagery, which is why it appears above as underrepresented rather than entirely absent.


## Conventions

* Text fields are UTF-8 encoded across all formats.
* Coordinates are expressed in **decimal degrees**.
* Spatial reference system is **WGS84 (EPSG:4326)**, as mandated by the GeoJSON specification ([RFC 7946, Section 4](https://datatracker.ietf.org/doc/html/rfc7946#section-4)).
* Longitude precedes latitude in GeoJSON geometry arrays.
* Latitude and longitude values are truncated to a maximum of **6 decimal places**, as suggested by the GeoJSON specification ([RFC 7946, Section 11.2](https://datatracker.ietf.org/doc/html/rfc7946#section-11.2)).
* GeoParquet geometries are stored as WKB, as suggested by the GeoParquet specification ([v1.1, section wkb](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#wkb)).
* GeoParquet files use Snappy compression.
* Polygon rings follow counterclockwise winding order, as suggested by the GeoParquet specification ([v1.1, section orientation](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#orientation)).
* Dates follow the **[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)** standard using the date-only format YYYY-MM-DD.
* Percentage values are expressed as integers between **0 and 100**.
* Grid cell identifiers follow the standardised **[EcoTrain Grid identification system](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-grid)**.
* Confidence levels follow **[IPCC uncertainty guidance](https://www.ipcc.ch/site/assets/uploads/2018/05/uncertainty-guidance-note.pdf)** (Mastrandrea et al., 2010).
* Pixel value encodings follow the **[Global Ecosystems Atlas standard classification scheme](https://github.com/Global-Ecosystems-Atlas/metadata)**.


## Glossary of Abbreviations

* EFG: Ecosystem Functional Group.
* GEA: Global Ecosystems Atlas.
* GET: Global Ecosystem Typology.
* GPS: Global Positioning System.
* IUCN: International Union for Conservation of Nature.
* WGS84: World Geodetic System 1984.
