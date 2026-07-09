# Land Capability Analysis (SKL) for Industrial Area — Obi Island, North Maluku

## Overview

This project presents a land capability analysis (Satuan Kemampuan Lahan / SKL) for an industrial development zone in Obi Island, North Maluku, Indonesia. The analysis evaluates the physical suitability of land across eight standard SKL parameters to identify areas with varying levels of development capability, classified on a 5-class scale from Class I (highest capability) to Class V (lowest capability).

The analysis was conducted independently using publicly available satellite-derived and government spatial datasets, with only the zone boundary provided as input from the requesting party.

---

## Study Area

**Location:** Obi Island, North Maluku, Indonesia
**Zone type:** Industrial development area
**Coordinate system:** UTM Zone 52S

---

## SKL Parameters Analyzed

This analysis covers all eight standard SKL parameters:

| No | Parameter |
|----|-----------|
| 1 | Morfologi (Morphology) | 
| 2 | Kemudahan Dikerjakan (Easily Build) |
| 3 | Kestabilan Lereng (Slope Stability) | 
| 4 | Kestabilan Pondasi (Foundation Stability) | 
| 5 | Ketersediaan Air (Water Availability) | 
| 6 | Drainase (Drainage) | 
| 7 | Erosi (Erosion) | 
| 8 | Pembuangan Limbah (Waste Disposal) | 
| 9 | Bencana Alam (Natural Hazard) | 

---

## Data Sources

| Dataset | Source | Description |
|---------|--------|-------------|
| DEM (Digital Elevation Model) | DEMNAS BIG | Elevation, slope, aspect derivation |
| rainfall | CHC (CHIRPS data) | Mean annual rainfall |
| ESA WorldCover | Google Earth Engine | Land use/land cover classification |
| Geology map | [Government source — e.g., PVMBG / BIG] | Foundation stability and hazard assessment |
| River network | BIG | Water availability and drainage |
| Hazard map |  | seismic and soil movement data |
| Zone boundary | Provided by requesting party | Analysis boundary delineation |

---

## Methodology

### Step 1 — Data Acquisition
All raster datasets were acquired through Google Earth Engine (WorldCover) and downloaded from government and organization portals (DEM, geology, river network, disaster map, CHIRPS rainfall data). A zone boundary was used to clip all layers to the study area extent.

### Step 2 — Parameter Scoring
Each SKL parameter was scored on a scale of 1 to 5 based on classification criteria adapted from:

> Pertiwi, N., Dewanti, A. N., & Kadri, M. K. (2021). Analisis Daya Dukung Permukiman di Kelurahan Manggar Baru. Ruang, 7(1), 9-21.

**Important methodological note:** The classification criteria referenced above were originally developed for settlement area suitability assessment. This project adapted those criteria for an industrial area context. As a result, some parameter thresholds may not fully reflect industrial-specific standards and should be interpreted with this limitation in mind. Future analysis would benefit from referencing PUPR or BKPRD industrial land capability guidelines specifically.

### Step 3 — SKL Composite Map
Individual parameter maps were overlaid and weighted to produce the final SKL composite map, classified into 5 classes:

| Class | Description |
|-------|-------------|
| SKL I | Very high capability — most suitable for development |
| SKL II | High capability — generally suitable with minor constraints |
| SKL III | Moderate capability — suitable with mitigation measures |
| SKL IV | Low capability — limited suitability, significant constraints |
| SKL V | Very low capability — not recommended for development |

### Step 4 — Map Production
All parameter maps and the final composite SKL map were produced using [QGIS / ArcGIS], following standard cartographic conventions.

---

## Outputs

### Parameter Maps
| Map | Preview |
|-----|---------|
| Morfologi | ![]() |
| Kestabilan Lereng | ![]() |
| Kestabilan Pondasi | ![]() |
| Ketersediaan Air | ![]() |
| Drainase | ![]() |
| Erosi | ![]() |
| Pembuangan Limbah | ![]() |
| Bencana Alam | ![]() |

### Final SKL Composite Map
![]()

---

## Key Findings

## Limitations
- SKL classification criteria were adapted from a settlement-area reference; industrial-specific thresholds were not available at the time of analysis.
- Geology data resolution may limit the precision of foundation stability and erosion assessments at local scale.
- CHIRPS mean rainfall data represent long-term average conditions and may not capture seasonal extremes relevant to drainage and water availability assessment.

---

## Tools Used
- **Google Earth Engine** — CHIRPS rainfall data, ESA WorldCover acquisition
- **QGIS / ArcGIS** — spatial analysis, parameter scoring, map production
- **Microsoft Excel** — area calculation

---

## Repository Structure

---

## Notes on Data Sharing

Raw spatial data files are not included in this repository due to file size constraints and data licensing. All datasets used are publicly accessible through the sources listed in the Data Sources table above. The zone boundary provided by the requesting party is excluded from this repository.

---

*Analysis conducted as part of technical competency assessment. All data sourced independently from publicly available datasets.*
  
