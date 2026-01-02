
ARCGIS 10.8 FILES - AIR POLLUTION ANALYSIS
==========================================

Files included:
1. pollution_points.shp - Point data (10,014 cities)
2. pollution_grid.shp - Grid aggregation (1425 cells)

Coordinate System: WGS 1984 (EPSG:4326)

Key Fields:
-----------
AQI - Air Quality Index
PM25_AQI - PM2.5 Air Quality Index
CO_AQI - Carbon Monoxide AQI
O3_AQI - Ozone AQI
NO2_AQI - Nitrogen Dioxide AQI
Country - Country name
City - City name
lat, lng - Coordinates

Recommended Analyses:
--------------------
1. Hot Spot Analysis (Getis-Ord Gi*) on AQI field
2. Spatial Autocorrelation (Moran's I) on AQI
3. Kriging interpolation on AQI
4. Cluster/Outlier Analysis (Anselin Local Moran's I)

Grid Statistics Fields:
----------------------
AQI_mean - Average AQI per cell
AQI_count - Number of cities per cell
AQI_min, AQI_max - Range per cell
PM25_AQI_mean - Average PM2.5 per cell
