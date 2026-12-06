---
title: Rainfall tools
description: >-
  QGIS Plugin to retrieve rainfall data from Open Meteo, and to interpolate
  manual rainfall data
version: 1.0.0
repoUrl: https://github.com/yaditio/Rainfall-tools
downloadUrl: https://github.com/yaditio/Rainfall-tools/releases
category: Plugin
---
**1. Rainfall Data Retrieval**  
You can download historical rainfall data from Open-Meteo using its API. Simply set your date range, select a location on the map, and download the data.  
The plugin also allows you to export the retrieved data into CSV and XLS formats.  
The rainfall data comes from ECMWF 5th generation atmospheric reanalysis dataset (ERA5), with historical records available from 1940 up to the present.  
  
**2. Rainfall Data Interpolation**  
You can also interpolate your own rainfall datasets using three methods:  
  
- Arithmetic Mean  
- Thiessen Polygon  
- Inverse Distance Weighting (IDW)  
  
Simply input your rainfall data from multiple stations, define your study area boundary, and run the interpolation.  
You can also export the resulting datasets to CSV/XLS formats and save the generated charts as image files.