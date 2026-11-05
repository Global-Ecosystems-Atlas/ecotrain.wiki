## Overview

The **EcoTrain Training and Validation Dataset** is a collection of training samples for **Ecosystem Functional Groups (EFGs)**, as defined in the **[IUCN Global Ecosystem Typology (GET)](https://global-ecosystems.org)**. Each training sample is built around a reference location and describes the EFGs present within a 10 m box and a 100 m box centred on it. The data is acquired primarily through satellite imagery interpretation, and provided at three spatial supports (point, 10 m polygon, and 100 m polygon) and in four file formats (GeoJSON, ESRI Shapefile, GeoParquet, and CSV). The dataset contributes to the **[Global Ecosystems Atlas (GEA)](https://www.globalecosystemsatlas.org)** initiative and is designed for use in Earth observation, spatial modelling, and machine learning workflows.

<p align="center">
<img width="960" height="473" alt="Spatial distribution of training samples in the latest version of EcoTrain (v0.1.9)" src="https://github.com/user-attachments/assets/87f2f85e-9aad-4dc3-b31b-3570223a8c3b">
<br>
<em>Spatial distribution of training samples in the latest version of EcoTrain (v0.1.9)</em>
</p>


## Files included

The EcoTrain Training and Validation Dataset is provided in four formats to ensure compatibility across different geospatial workflows: **GeoJSON**, **zipped ESRI Shapefile**, **GeoParquet**, and **CSV**. Three spatial supports are provided, sharing an identical attribute schema and differing only by geometry representation:

- **`ecotrain_pts`** — Point geometry at the reference location
- **`ecotrain_10m`** — Square polygon (10 m x 10 m) centred on the reference location
- **`ecotrain_100m`** — Square polygon (100 m x 100 m) centred on the reference location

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

- **Sample point**: A geographic location selected for annotation, consisting of a geometry (its location) and a set of fields that have not yet been populated.
- **Annotate**: To populate the fields of a sample point by applying expert knowledge to what is observed at that location.
- **Training sample**: A sample point that has been annotated, consisting of a geometry (its location) and its populated fields. The term used to describe this geometry/fields combination differs by file format — a _Feature_ in GeoJSON, a _Record_ in Shapefile, and so on. To avoid confusion across formats, this document uses training sample as the generic, format-independent term throughout.
- **Training dataset**: A collection of training samples used to train, calibrate, or validate models.


## Methodology

### Sampling strategy

Each sample point is selected using one of four sampling strategies.
- **`Stratified`**: the sample point is drawn from a spatially stratified design based on [RESOLVE Ecoregions](https://www.resolve.org/ecoregions) (see [EcoTrain Sample Points dataset](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-sample-points)).
- **`Interactive`**: the sample point is manually placed by an annotator at a location of interest.
- **`Validation`**: the sample point reuses the location and identifier of an existing `Stratified` sample point and is independently annotated by a different annotator, to support assessment of inter-annotator agreement.
- **`Refinement`**: the sample point is manually placed by an annotator in an area where a model has low confidence or makes known classification errors, to improve the model's prediction accuracy.

### Dominant and secondary EFG

A sample point is annotated in two boxes centred on its reference location: a 10 m box and a 100 m box. In each box, the annotator assigns a **dominant EFG** and, where a second EFG is present, a **secondary EFG**. The dominant EFG is the one covering the largest area of the box, and the secondary EFG the one covering the second largest. If a box contains more than two EFGs, only these two are recorded. This ranking is based on spatial extent, not on the annotator's confidence or the probability of one EFG over the other.

For example, consider a sample point on a river bordered by a strip of rainforest.

In the 100 m box centred on the reference location, the river covers more area than the rainforest, so the river is the dominant EFG. The annotator recognises characteristics of both _F1.2 Permanent lowland rivers_ and _F1.5 Seasonal lowland rivers_ in the river, and has to choose one. In this example, the annotator chooses _F1.5_ over _F1.2_, because seasonality is the main ecological driver of the river, and records _F1.5_ as the dominant EFG. The surrounding vegetation, which the annotator is confident is _T1.1 Tropical/Subtropical lowland rainforests_, covers less of the box and is recorded as the secondary EFG.

The 10 m box centred on the reference location lies entirely within the river, so the box is homogeneous. _F1.5_ is again recorded as the dominant EFG, and no secondary EFG is recorded, because the secondary EFG is defined by spatial extent and no other EFG covers any part of the 10 m box. _F1.2_, the alternative the annotator did not choose, is not recorded as a secondary EFG either, because it describes the same river and not a different part of the box.

The secondary EFG is therefore never the unchosen alternative to the dominant EFG (in this example, _F1.2_). When present, it is always the EFG covering the second largest area of the box.

<p align="center">
<img width="600" height="400" alt="Dominant and secondary EFGs example" src="https://github.com/user-attachments/assets/fbd9f89d-4c14-4b73-bf3e-16b9ff8699dd" />
<br>
<em>
Dominant and secondary EFGs <br>
10 m box: dominant F1.X, no secondary EFG <br>
100 m box: dominant F1.X, secondary T1.1
</em>
</p>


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

The **Required** column indicates whether a field is guaranteed to be populated. `Yes` means the field is always filled for every training sample. `No` means the field may be empty, depending on the training sample (e.g. optional comments, or a secondary EFG that is only recorded when a second EFG is present).


| Field name | Short field name | Description | Type | Required | Format | Constraint | Example |
| ---------- | ---------------- | ----------- | ---- | -------- | ------ | ---------- | ------- |
| longitude | longitude | Longitude of the reference location, in decimal degrees | Float | Yes | | Rounded to 6 decimal places | 146.846677 |
| latitude | latitude | Latitude of the reference location, in decimal degrees | Float | Yes | | Rounded to 6 decimal places | -19.169063 |
| sample_id | sample_id | Identifier of the training sample, unique except for `Validation` training samples, which share the sample_id of their `Stratified` counterpart | Integer | Yes | | | 38167 |
| grid_id | grid_id | Identifier of the EcoTrain grid cell containing the training sample | String | Yes | | Values as defined by the EcoTrain Grid identification system | KK_13 |
| dataset_id | dataset_id | Identifier of the training dataset from which the training sample originates | String | Yes | | | ecotrain_training_data |
| method | method | Source of the information used to annotate the training sample | String | Yes | | Allowed values: `Satellite imagery`, `Fieldwork` | Satellite imagery |
| sample_type | samp_type | Sampling strategy used to select the training sample | String | Yes | | Allowed values: `Stratified`, `Interactive`, `Validation`, `Refinement` (see [Sampling strategy](#sampling-strategy)) | Interactive |
| get_version | get_v | Version of the IUCN Global Ecosystem Typology (GET) used to annotate the training sample | String | Yes | vX.Y | | v2.1 |
| annotation_date | annot_date | Most recent date on which the training sample was annotated | Date | Yes | YYYY-MM-DD | | 2026-06-01 |
| valid_start_date | start_date | Start date of the period during which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample | Date | Yes | YYYY-MM-DD | | 2025-01-01 |
| valid_end_date | end_date | End date of the period during which the EFG assignments at the 10 m and 100 m scales are considered valid for the training sample | Date | Yes | YYYY-MM-DD | | 2025-12-31 |
| data_provider | provider | Organisation or project providing the training sample | String | Yes | | | Global Ecosystems Atlas |
| data_producer | producer | Group that annotated the training sample | String | Yes | | | JCU Global Ecology Lab | 
| annotator_name | annot_name | Name of the person who annotated the training sample | String | Yes | | | Frankie |
| reviewer_name | rev_name | Name of the person who provided an independent review of the training sample, if applicable | String | No | | | |
| annotator_comment | annot_com | Comment from the annotator providing additional context for the training sample | String | No | | | Vine thicket along Nelly Bay Road |
| reviewer_comment | rev_com | Comment from the reviewer providing additional context or feedback | String | No | | | |
| get_efg_code_dominant_10m | efg_10m | Code of the dominant EFG within a 10 m box centred on the reference location | String | Yes | RealmBiome.EFG | Values as defined by the GET | T1.2 |
| get_efg_name_dominant_10m | efgn_10m | Name of the dominant EFG within a 10 m box centred on the reference location | String | Yes | | Values as defined by the GET | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_10m | bion_10m | Name of the dominant biome within a 10 m box centred on the reference location | String | Yes | | Values as defined by the GET | Tropical-subtropical forests biome |
| get_realm_name_dominant_10m | rean_10m | Name of the dominant realm within a 10 m box centred on the reference location | String | Yes | | Values as defined by the GET | Terrestrial |
| homogeneity_estimate_dominant_10m | hom_10m | Percentage area covered by the dominant EFG within the 10 m box centred on the reference location | Integer | Yes | | Range: 0–100 | 100 |
| get_efg_code_dominant_100m | efg_100m | Code of the dominant EFG within a 100 m box centred on the reference location | String | No | RealmBiome.EFG | Values as defined by the GET | T1.2 |
| get_efg_name_dominant_100m | efgn_100m | Name of the dominant EFG within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Tropical/Subtropical dry forests and thickets |
| get_biome_name_dominant_100m | bion_100m | Name of the dominant biome within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Tropical-subtropical forests biome |
| get_realm_name_dominant_100m | rean_100m | Name of the dominant realm within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Terrestrial |
| homogeneity_estimate_dominant_100m | hom_100m | Percentage area covered by the dominant EFG within the 100 m box centred on the reference location | Integer | No | | Range: 0–100 | 90 |
| confidence_level_dominant | efg_conf | Confidence level in the annotation of the dominant EFG and its homogeneity at the 10 m and 100 m scales | Integer | Yes | | Range: 1–5 (1 = very low, 2 = low, 3 = medium, 4 = high, 5 = very high) | 3 |
| get_efg_code_secondary_10m | efg2_10m | Code of the secondary EFG within a 10 m box centred on the reference location, if present | String | No | RealmBiome.EFG | Values as defined by the GET | |
| get_efg_name_secondary_10m | efg2n_10m | Name of the secondary EFG within a 10 m box centred on the reference location | String | No | | Values as defined by the GET | |
| get_biome_name_secondary_10m | bio2n_10m | Name of the secondary biome within a 10 m box centred on the reference location | String | No | | Values as defined by the GET | |
| get_realm_name_secondary_10m | rea2n_10m | Name of the secondary realm within a 10 m box centred on the reference location | String | No | | Values as defined by the GET | |
| homogeneity_estimate_secondary_10m | hom2_10m | Percentage area covered by the secondary EFG within the 10 m box centred on the reference location | Integer | No | | Range: 0–100 | |
| get_efg_code_secondary_100m | efg2_100m | Code of the secondary EFG within a 100 m box centred on the reference location, if present | String | No | RealmBiome.EFG | Values as defined by the GET | T7.4 |
| get_efg_name_secondary_100m | efg2n_100m | Name of the secondary EFG within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Urban and industrial ecosystems |
| get_biome_name_secondary_100m | bio2n_100m | Name of the secondary biome within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Intensive land-use biome |
| get_realm_name_secondary_100m | rea2n_100m | Name of the secondary realm within a 100 m box centred on the reference location | String | No | | Values as defined by the GET | Terrestrial |
| homogeneity_estimate_secondary_100m | hom2_100m | Percentage area covered by the secondary EFG within the 100 m box centred on the reference location | Integer | No | | Range: 0–100 | 10 |
| confidence_level_secondary | efg2_conf | Confidence level in the annotation of the secondary EFG and its homogeneity at the 10 m and 100 m scales | Integer | No | | Range: 1–5 (1 = very low, 2 = low, 3 = medium, 4 = high, 5 = very high) | 5 |
| get_efg_pixel_val_dominant_10m | efgv_10m | Standard numeric pixel value for dominant EFG at 10 m | Integer | Yes | | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 2 |
| get_biome_pixel_val_dominant_10m | biov_10m | Standard numeric pixel value for dominant biome at 10 m | Integer | Yes | | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 1 |
| get_realm_pixel_val_dominant_10m | reav_10m | Standard numeric pixel value for dominant realm at 10 m | Integer | Yes | | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 1 |
| get_efg_pixel_val_dominant_100m | efgv_100m | Standard numeric pixel value for dominant EFG at 100 m | Integer | Yes | | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 2 |
| get_biome_pixel_val_dominant_100m | biov_100m | Standard numeric pixel value for dominant biome at 100 m | Integer | Yes | | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 1 |
| get_realm_pixel_val_dominant_100m | reav_100m | Standard numeric pixel value for dominant realm at 100 m | Integer | Yes | | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 1 |
| get_efg_pixel_val_secondary_10m | efg2v_10m | Standard numeric pixel value for secondary EFG at 10 m | Integer | Yes | | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 0 |
| get_biome_pixel_val_secondary_10m | bio2v_10m | Standard numeric pixel value for secondary biome at 10 m | Integer | Yes | | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 0 |
| get_realm_pixel_val_secondary_10m | rea2v_10m | Standard numeric pixel value for secondary realm at 10 m | Integer | Yes | | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 0 |
| get_efg_pixel_val_secondary_100m | efg2v_100m | Standard numeric pixel value for secondary EFG at 100 m | Integer | Yes | | Range: 1–170 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 49 |
| get_biome_pixel_val_secondary_100m | bio2v_100m | Standard numeric pixel value for secondary biome at 100 m | Integer | Yes | | Range: 1–25 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 7 |
| get_realm_pixel_val_secondary_100m | rea2v_100m | Standard numeric pixel value for secondary realm at 100 m | Integer | Yes | | Range: 1–10 (0 = no data, 255 = not referable). Values as defined by the GEA standard classification scheme. | 1 |


## Temporal coverage

Observation period: **2025-01-01** until present


## Spatial coverage

Global coverage.


## Conventions

- Text fields are UTF-8 encoded for all formats.
- Missing or not-applicable values are encoded as [tbd — confirm per format (empty string in CSV/GeoJSON, `null` in GeoParquet, blank in Shapefile DBF)].
- Coordinates are expressed in **decimal degrees**.
- Coordinate reference system is **WGS84 (EPSG:4326)** for all formats, as mandated by the GeoJSON specification ([RFC 7946, Section 4](https://datatracker.ietf.org/doc/html/rfc7946#section-4)).
- Longitude precedes latitude in GeoJSON geometry arrays.
- Latitude and longitude values are rounded to **6 decimal places**, as suggested by the GeoJSON specification ([RFC 7946, Section 11.2](https://datatracker.ietf.org/doc/html/rfc7946#section-11.2)).
- Dates follow the **[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)** standard using the date-only format YYYY-MM-DD.
- Percentage values are expressed as integers between **0 and 100**.
- Grid cell identifiers follow the standardised **[EcoTrain Grid identification system](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-grid)**.
- Confidence levels follow **[IPCC uncertainty guidance](https://www.ipcc.ch/site/assets/uploads/2018/05/uncertainty-guidance-note.pdf)** (Mastrandrea et al., 2010).
- Pixel values follow the **[Global Ecosystems Atlas standard classification scheme](https://github.com/Global-Ecosystems-Atlas/metadata)**.
- GeoParquet geometries are stored as WKB, as suggested by the GeoParquet specification ([v1.1, section wkb](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#wkb)).
- GeoParquet files use Snappy compression.
- GeoParquet polygon rings follow counterclockwise winding order, as suggested by the GeoParquet specification ([v1.1, section orientation](https://github.com/opengeospatial/geoparquet/blob/v1.1.0/format-specs/geoparquet.md#orientation)).
- CSV files store geometry data in the `geometry` column using the Well-Known Text (WKT) format.


## Known limitations

### Ecosystem Functional Group coverage

Most training samples are annotated through satellite imagery interpretation, which limits the coverage across EFGs. Coverage is not exhaustive for the following reasons:

1. **Some EFGs are underrepresented** due to their inherently rare occurrence in nature:
   - _F2.8 Artesian springs and oases_
   - _F2.9 Geothermal pools and wetlands_
   - _M4.1 Submerged artificial structures_

2. **Some EFGs, biomes, or realms are not represented or only rarely represented**, since their physical nature makes them nearly impossible to detect using satellite imagery:
   - _S Subterranean_ realm
   - _SF Subterranean-Freshwater_ realm
   - _SM Subterranean-Marine_ realm
   - _M2 Pelagic ocean waters_ biome
   - _M3 Deep sea floors_ biome
   - _F2.10 Subglacial lakes_
   <br>

   > A few EFGs may still be present where part of the ecosystem is visible from above. For example, the pool of _SM1.2 Anchialine pools_ can sometimes be visible in satellite imagery, and cave or tunnel entrances can be visible for the _S Subterranean_ realm.

3. **_MFT1.1 Coastal river deltas_ are not mapped as a discrete EFG**, because they are inherently mosaics of other functional groups rather than a spatially uniform, independently identifiable unit.


### Coordinate consistency with the EcoTrain Sample Points dataset

Training samples in the EcoTrain Training and Validation Dataset are expected to share identical coordinates with the corresponding sample point (matched by `sample_id`) in the [EcoTrain Sample Points dataset](https://github.com/Global-Ecosystems-Atlas/ecotrain/wiki/ecotrain-sample-points). In practice, a small number of training samples may be slightly shifted relative to their original coordinates.

This can happen due to coordinate reprojection or rounding errors during the annotation process, when data is imported into or exported from the annotation software [OlmoEarth](https://olmoearth.allenai.org/). This effect is more likely to occur near the poles, where projection distortion is greatest.

Almost all training samples retain their exact original coordinates. Where a shift does occur, it is guaranteed to be under **1 metre**, a threshold considered acceptable in the context of ecosystem mapping.


## Glossary of abbreviations

- EFG: Ecosystem Functional Group.
- GEA: Global Ecosystems Atlas.
- GET: Global Ecosystem Typology.
- IUCN: International Union for Conservation of Nature.
- WGS84: World Geodetic System 1984.
