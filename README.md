## Old-Growth Forest Distribution Analysis – Vancouver Island

This project evaluates the distribution of old-growth forests across Vancouver Island using the Vegetation Resource Inventory (VRI) dataset and spatial analysis workflows in ArcGIS Pro. The objective was to estimate the proportion of old-growth forest within landscape units and compare those values against provincial biodiversity targets used in forest management planning.

Large provincial datasets were queried from a PostgreSQL database using SQL to isolate managed forest polygons and relevant attributes. These data were intersected with land ownership layers to identify crown forest lands and with human disturbance datasets to account for areas affected by recent development or harvesting. Forest stands were then classified into seral stages (Early, Mid, Mature, Old) using biogeoclimatic zone–specific age thresholds derived from provincial standards.

The analysis calculated total forest area and old-growth forest area within each Landscape Unit and BEC subzone combination. These values were used to compute the percentage of old growth and compare it to provincial “high threshold” targets defined for each ecological subzone. The difference between observed old-growth percentages and management targets was mapped to visualize areas where conservation objectives are being exceeded or where old-growth representation is below recommended levels.

This workflow demonstrates how large forest inventory datasets can be integrated with spatial overlays and attribute modelling to evaluate landscape-level forest structure and biodiversity targets.

## Key outputs:
- Old-growth forest classification derived from VRI stand age
- Landscape-unit scale estimates of total and old-growth forest area
- Percentage of old growth within each ecological subzone
- Spatial map showing deviation from provincial old-growth targets across Vancouver Island

## Tools and methods

- SQL queries on PostgreSQL geospatial databases
- ArcGIS Pro cartographic modelling and geoprocessing
- Vegetation Resource Inventory (VRI) analysis
- Spatial overlay and attribute-based forest classification
- Landscape-level biodiversity target assessment

## Final Map
![Old Growth Distribution Map](LayoutBorderless.png)
