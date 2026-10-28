## Overview

The **EcoTrain Training and Validation Dataset** represents **Ecosystem Functional Group (EFG)** training data, as defined in the **[IUCN Global Ecosystem Typology (GET)](https://global-ecosystems.org)**. Each training sample is built around a reference GPS location, at which the EFG is annotated within a 10 m box and a 100 m box centered on that point. The data is acquired primarily through satellite imagery interpretation, and provided at three spatial supports (point, 10 m polygon, and 100 m polygon) and in four file formats (GeoJSON, ESRI Shapefile, GeoParquet, and CSV). The dataset contributes to the **[Global Ecosystems Atlas](https://www.globalecosystemsatlas.org)** and is designed for use in Earth observation, spatial modelling, and machine learning workflows.

<p align="center">
<img width="960" height="473" alt="ecotrain_training_data_v0_1_9_map_thumbnail" src="https://github.com/user-attachments/assets/87f2f85e-9aad-4dc3-b31b-3570223a8c3b" />
</p>


## Files included

The EcoTrain Training and Validation Dataset is provided in four formats to ensure compatibility across different geospatial workflows: **GeoJSON**, **zipped ESRI Shapefile**, **GeoParquet**, and **CSV**. Three spatial supports are provided, sharing an identical attribute schema and differing only by geometry representation:

- **`ecotrain_pts`** — Point geometry at the reference GPS location
- **`ecotrain_10m`** — Square polygon (10 m x 10 m) centred on the reference GPS location
- **`ecotrain_100m`** — Square polygon (100 m x 100 m) centred on the reference GPS location

<div align="center"><b>⚠️ The data will be publicly available at the end of the year ⚠️</b></div><br>

<table align="center">
  <thead>
    <tr>
      <th colspan="4" align="center">
        EcoTrain Training and Validation Dataset (v0.1.9 - latest)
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


## Definitions

- **Sample point**: A geographic location selected for annotation, consisting of a geometry (its location) and a set of descriptive fields that have not yet been populated.
- **Annotate**: To examine and interpret a sample point, determine the appropriate values for its descriptive fields, and populate those fields.
- **Training sample**: An annotated sample point, consisting of a geometry (its location) and its populated descriptive fields. The term used to describe this geometry/fields combination differs by file format — a _Feature_ in GeoJSON, a _Record_ in Shapefile, and so on. To avoid confusion across formats, this document uses training sample as the generic, format-independent term throughout.
- **Training dataset**: A collection of training samples used to train, calibrate, or validate models.

<p align="center">
<img width="700" height="153" alt="Sample Annotation Workflow Diagram" src="https://github.com/user-attachments/assets/f63b1d87-514b-4055-8b96-8494601e2bc1" />
</p>


## Methodology

### Sampling strategy

Training samples are assigned one of three sampling strategies:
- **`Stratified`** — samples are selected using a spatially stratified design based on [RESOLVE Ecoregions](https://www.resolve.org/ecoregions).
- **`Interactive`** — samples are manually placed by the annotator at locations of interest, rather than drawn from the stratified design.
- **`Validation`** — samples reuse the location and identifier of an existing stratified sample but are independently annotated by a different analyst, to support assessment of inter-annotator agreement.

### Dominant vs. secondary EFG

For each spatial support (10 m and 100 m), a training sample may be assigned up to two Ecosystem Functional Groups (EFGs): a **dominant** EFG and, where relevant, a **secondary** EFG. This distinction reflects the relative spatial extent of each EFG within the assessed area, not the annotator's confidence or the probability of one classification over the other.

For example, at the 100 m scale, a sample area might contain a river bordered by a strip of rainforest. The annotator identifies characteristics consistent with both _F1.2 Permanent lowland rivers_ and _F1.5 Seasonal lowland rivers_ for the river itself, and is confident that the surrounding vegetation is _T1.1 Tropical/Subtropical lowland rainforests_. Because the river occupies more of the 100 m area than the rainforest, it is recorded as the dominant EFG — with the annotator choosing whichever of _F1.2_ or _F1.5_ best matches the river's characteristics — and the rainforest is recorded as the secondary EFG. The secondary EFG is therefore the ecosystem type covering less area within the sample, not a lower-confidence alternative to the dominant classification.


## Data format and structure

### Format

- File formats: [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946), [ESRI Shapefile](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf), [GeoParquet](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md), and CSV.
- Coordinate reference system: WGS84 (EPSG:4326)
- Geometry type:
  - `Point` (`ecotrain_pts`)
  - `Polygon` (`ecotrain_10m`)
  - `Polygon` (`ecotrain_100m`)


### Data dictionary

Two field name columns are provided: **Field name** is the standard name used across GeoJSON, GeoParquet, and CSV. **Short field name** is used exclusively in the ESRI Shapefile format, which imposes a 10-character limit on field names.

The **Required** column indicates whether a field is guaranteed to be populated. `Yes` means the field is always filled for every training sample. `No` means the field may be empty, depending on the sample (e.g. optional review fields, or a secondary EFG that is only recorded when a second ecosystem type is present).


| Field name                          | Short field name | Description                                                                                                         | Type    | Required | Format         | Constraint                                                                                                    | Example                                       |
| ----------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------- | ------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| longitude                           | longitude        | Longitude of the reference GPS location, in decimal degrees                                                         | Float   | Yes      |                | Truncated to 6 decimal places                                                                                 | 146.846677                                    |
| latitude                            | latitude         | Latitude of the reference GPS location, in decimal degrees                                                          | Float   | Yes      |                | Truncated to 6 decimal places                                                                                 | -19.169063                                    |
| sample_id                           | sample_id        | Unique identifier for each training sample. Validation samples reuse the sample_id of their Stratified counterpart  | Integer | Yes      |                |                                                                                                               | 38167                                         |
| grid_id                             | grid_id          | Identifier of the EcoTrain grid cell containing the training sample                                                 | String  | Yes      |                | Values as defined by the EcoTrain Grid identification system                                                  | KK_13                                         |
| dataset_id                          | dataset_id       | Identifier of the training dataset from which the training sample originates                                        | String  | Yes      |                |                                                                                                               | ecotrain_training_data                        |
| method                              | method           | Method used to acquire or interpret the training sample                                                             | String  | Yes      |                | Allowed values: `Satellite imagery`, `Fieldwork`                                                              | Satellite imagery                             |
| sample_type                         | samp_type        | Sampling strategy used to select the training sample                                                                | String  | Yes      |                | Allowed values: `Stratified`, `Interactive`, `Validation` (see [Sampling strategy](#sampling-strategy))       | Interactive                                   |
| get_version                         | get_v            | Version of the IUCN Global Ecosystem Typology (GET) in which the training sample was assessed                       | String  | Yes      | vX.Y           |                                                                                                               | v2.1                                          |
| annotation_date                     | annot_date       | Most recent date on which the training sample was evaluated                                                         | Date    | Yes      | YYYY-MM-DD     |                                                                                                               | 2026-06-01                                    |
| valid_start_date                    | start_date       | Start date from which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample | Date    | Yes      | YYYY-MM-DD     |                                                                                                               | 2025-01-01                                    |
| valid_end_date                      | end_date         | End date from which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample   | Date    | Yes      | YYYY-MM-DD     |                                                                                                               | 2025-12-31                                    |
| data_provider                       | provider         | Organisation or project providing the training sample                                                               | String  | Yes      |                |                                                                                                               | Global Ecosystems Atlas                       |
| data_producer                       | producer         | Group responsible for producing the training sample                                                                 | String  | Yes      |                |                                                                                                               | JCU Global Ecology Lab                        |
| annotator_name                      | annot_name         | Name of the analyst who annotated or collected the training sample                                                | String  | Yes      |                |                                                                                                               | Frankie                                       |
| reviewer_name                       | rev_name         | Name of the analyst who provided an independent review, if applicable                                               | String  | No       |                |                                                                                                               |                                               |
| annotator_comment                   | annot_com          | Analyst comment providing additional context for the training sample                                                | String  | No       |                |                                                                                                               | Vine thicket along Nelly Bay Road             |
| reviewer_comment                    | rev_com          | Reviewer comment providing additional context or feedback                                                           | String  | No       |                |                                                                                                               |                                               |
| get_efg_code_dominant_10m           | efg_10m          | Code of the dominant EFG within a 10 m box centered on the reference location                                       | String  | Yes      | RealmBiome.EFG | Values as defined by the GET                                                                                  | T1.2                                          |
| get_efg_name_dominant_10m           | efgn_10m         | Name of the dominant EFG within a 10 m box centered on the reference location                                       | String  | Yes      |                | Values as defined by the GET                                                                                  | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_10m         | bion_10m         | Name of the dominant biome within a 10 m box centered on the reference location                                     | String  | Yes      |                | Values as defined by the GET                                                                                  | Tropical-subtropical forests biome            |
| get_realm_name_dominant_10m         | rean_10m         | Name of the dominant realm within a 10 m box centered on the reference location                                     | String  | Yes      |                | Values as defined by the GET                                                                                  | Terrestrial                                   |
| homogeneity_estimate_dominant_10m   | hom_10m          | Percentage area covered by the dominant EFG within the 10 m box centered on the reference location                  | Integer | Yes      |                | Range: 0–100                                                                                                  | 100                                           |
| get_efg_code_dominant_100m          | efg_100m         | Code of the dominant EFG within a 100 m box centered on the reference location                                      | String  | No       | RealmBiome.EFG | Values as defined by the GET                                                                                  | T1.2                                          |
| get_efg_name_dominant_100m          | efgn_100m        | Name of the dominant EFG within a 100 m box centered on the reference location                                      | String  | No       |                | Values as defined by the GET                                                                                  | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_100m        | bion_100m        | Name of the dominant biome within a 100 m box centered on the reference location                                    | String  | No       |                | Values as defined by the GET                                                                                  | Tropical-subtropical forests biome            |
| get_realm_name_dominant_100m        | rean_100m        | Name of the dominant realm within a 100 m box centered on the reference location                                    | String  | No       |                | Values as defined by the GET                                                                                  | Terrestrial                                   |
| homogeneity_estimate_dominant_100m  | hom_100m         | Percentage area covered by the dominant EFG within the 100 m box centered on the reference location                 | Integer | No       |                | Range: 0–100                                                                                                  | 90                                            |
| confidence_level_dominant           | efg_conf         | Confidence level in the assessment of the dominant EFG and its homogeneity at the 10 m and 100 m scales             | Integer | Yes      |                | Range: 1–5 (1 = very low, 2 = low, 3 = medium, 4 = high, 5 = very high)                                       | 3                                             |
| get_efg_code_secondary_10m          | efg2_10m         | Code of the secondary EFG within a 10 m box centered on the reference location, if present                          | String  | No       | RealmBiome.EFG | Values as defined by the GET                                                                                  |                                               |
| get_efg_name_secondary_10m          | efg2n_10m        | Name of the secondary EFG within a 10 m box centered on the reference location                                      | String  | No       |                | Values as defined by the GET                                                                                  |                                               |
| get_biome_name_secondary_10m        | bio2n_10m        | Name of the secondary biome within a 10 m box centered on the reference location                                    | String  | No       |                | Values as defined by the GET                                                                                  |                                               |
| get_realm_name_secondary_10m        | rea2n_10m        | Name of the secondary realm within a 10 m box centered on the reference location                                    | String  | No       |                | Values as defined by the GET                                                                                  |                                               |
| homogeneity_estimate_secondary_10m  | hom2_10m         | Percentage area covered by the secondary EFG within the 10 m box centered on the reference location                 | Integer | No       |                | Range: 0–100                                                                                                  |                                               |
| get_efg_code_secondary_100m         | efg2_100m        | Code of the secondary EFG within a 100 m box centered on the reference location, if present                         | String  | No       | RealmBiome.EFG | Values as defined by the GET                                                                                  | T7.4                                          |
| get_efg_name_secondary_100m         | efg2n_100m       | Name of the secondary EFG within a 100 m box centered on the reference location                                     | String  | No       |                | Values as defined by the GET                                                                                  | Urban and industrial ecosystems               |
| get_biome_name_secondary_100m       | bio2n_100m       | Name of the secondary biome within a 100 m box centered on the reference location                                   | String  | No       |                | Values as defined by the GET                                                                                  | Intensive land-use biome                      |
| get_realm_name_secondary_100m       | rea2n_100m       | Name of the secondary realm within a 100 m box centered on the reference location                                   | String  | No       |                | Values as defined by the GET                                                                                  | Terrestrial                                   |
| homogeneity_estimate_secondary_100m | hom2_100m        | Percentage area covered by the secondary EFG within the 100 m box centered on the reference location                | Integer | No       |                | Range: 0–100                                                                                                  | 10                                            |
| confidence_level_secondary          | efg2_conf        | Confidence level in the assessment of the secondary EFG and its homogeneity at the 10 m and 100 m scales            | Integer | No       |                | Range: 1–5 (1 = very low, 2 = low, 3 = medium, 4 = high, 5 = very high)                                       | 5                                             |
| get_efg_pixel_val_dominant_10m      | efgv_10m         | Standard numeric pixel value for dominant EFG at 10 m                                                               | Integer | Yes      |                | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 2                                             |
| get_biome_pixel_val_dominant_10m    | biov_10m         | Standard numeric pixel value for dominant biome at 10 m                                                             | Integer | Yes      |                | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 1                                             |
| get_realm_pixel_val_dominant_10m    | reav_10m         | Standard numeric pixel value for dominant realm at 10 m                                                             | Integer | Yes      |                | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 1                                             |
| get_efg_pixel_val_dominant_100m     | efgv_100m        | Standard numeric pixel value for dominant EFG at 100 m                                                              | Integer | Yes      |                | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 2                                             |
| get_biome_pixel_val_dominant_100m   | biov_100m        | Standard numeric pixel value for dominant biome at 100 m                                                            | Integer | Yes      |                | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 1                                             |
| get_realm_pixel_val_dominant_100m   | reav_100m        | Standard numeric pixel value for dominant realm at 100 m                                                            | Integer | Yes      |                | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 1                                             |
| get_efg_pixel_val_secondary_10m     | efg2v_10m        | Standard numeric pixel value for secondary EFG at 10 m                                                              | Integer | Yes      |                | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 0                                             |
| get_biome_pixel_val_secondary_10m   | bio2v_10m        | Standard numeric pixel value for secondary biome at 10 m                                                            | Integer | Yes      |                | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 0                                             |
| get_realm_pixel_val_secondary_10m   | rea2v_10m        | Standard numeric pixel value for secondary realm at 10 m                                                            | Integer | Yes      |                | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 0                                             |
| get_efg_pixel_val_secondary_100m    | efg2v_100m       | Standard numeric pixel value for secondary EFG at 100 m                                                             | Integer | Yes      |                | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 49                                            |
| get_biome_pixel_val_secondary_100m  | bio2v_100m       | Standard numeric pixel value for secondary biome at 100 m                                                           | Integer | Yes      |                | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 7                                             |
| get_realm_pixel_val_secondary_100m  | rea2v_100m       | Standard numeric pixel value for secondary realm at 100 m                                                           | Integer | Yes      |                | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme.  | 1                                             |


## Temporal coverage

Observation period: **2025-01-01** until present


## Spatial coverage

Global coverage across terrestrial, marine, freshwater, and subterranean realms.


## Conventions

- Text fields are UTF-8 encoded across all formats.
- Missing or not-applicable values are encoded as [tbd — confirm per format (empty string in CSV/GeoJSON, `null` in GeoParquet, blank in Shapefile DBF)].
- Coordinates are expressed in **decimal degrees**.
- Spatial reference system is **WGS84 (EPSG:4326)**, as mandated by the GeoJSON specification ([RFC 7946, Section 4](https://datatracker.ietf.org/doc/html/rfc7946#section-4)).
- Longitude precedes latitude in GeoJSON geometry arrays.
- Latitude and longitude values are truncated to a maximum of **6 decimal places**, as suggested by the GeoJSON specification ([RFC 7946, Section 11.2](https://datatracker.ietf.org/doc/html/rfc7946#section-11.2)).
- Dates follow the **[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)** standard using the date-only format YYYY-MM-DD.
- Percentage values are expressed as integers between **0 and 100**.
- Grid cell identifiers follow the standardised **[EcoTrain Grid identification system](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-grid)**.
- Confidence levels follow **[IPCC uncertainty guidance](https://www.ipcc.ch/site/assets/uploads/2018/05/uncertainty-guidance-note.pdf)** (Mastrandrea et al., 2010).
- Pixel value encodings follow the **[Global Ecosystems Atlas standard classification scheme](https://github.com/Global-Ecosystems-Atlas/metadata)**.
- GeoParquet geometries are stored as WKB, as suggested by the GeoParquet specification ([v1.1, section wkb](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#wkb)).
- GeoParquet files use Snappy compression.
- GeoParquet polygon rings follow counterclockwise winding order, as suggested by the GeoParquet specification ([v1.1, section orientation](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#orientation)).
- CSV files store geometry data in the `geometry` column using the Well-Known Text (WKT) format.


## Known Limitations

### Ecosystem Functional Group coverage

The EcoTrain Training and Validation Dataset contains Ecosystem Functional Groups (EFGs) as defined in the IUCN Global Ecosystem Typology, with most training samples acquired through satellite imagery interpretation. However, coverage across all EFGs is not exhaustive for the following reasons:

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
   <br>

   > The one exception is SM1.2 Anchialine pools. Unlike the other entries in this list, the pool itself can sometimes be visible in satellite imagery, which is why it appears above as underrepresented rather than entirely absent.

3. **MFT1.1 Coastal river deltas are not mapped as a discrete EFG**, because they are inherently mosaics of other functional groups rather than a spatially uniform, independently identifiable unit.


### Coordinate consistency with the EcoTrain Sample Points dataset

Training samples in the EcoTrain Training and Validation Dataset are expected to share identical coordinates with the corresponding sample point (matched by `sample_id`) in the [EcoTrain Sample Points dataset](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-sample-points). In practice, a small number of training samples may be slightly shifted relative to their original coordinates.

This can happen due to coordinate reprojection or rounding errors during the annotation process, when data is imported into or exported from the annotation software (OlmoEarth). This effect is more likely to occur near the poles, where projection distortion is greatest.

Almost all training samples retain their exact original coordinates. Where a shift does occur, it is guaranteed to be under **1 metre**, a threshold considered acceptable in the context of ecosystem mapping.


## Glossary of Abbreviations

- EFG: Ecosystem Functional Group.
- GEA: Global Ecosystems Atlas.
- GET: Global Ecosystem Typology.
- GPS: Global Positioning System.
- IUCN: International Union for Conservation of Nature.
- WGS84: World Geodetic System 1984.
