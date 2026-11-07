# Climate Observatory — Italian municipalities, 1951–2025

Live: **https://agapitosantangelo.github.io/climate/**

An interactive map of seventy-five years of temperature, precipitation and snowfall for all 7,903
Italian municipalities, from the ERA5-Land reanalysis, with anomalies against the 1961–1990
reference period and warming trends by elevation band and region.

## What it shows

- **Map** — five variables (mean, summer and winter temperature; annual precipitation; snowfall
  water equivalent), as anomalies vs 1961–1990 or absolute values, year slider 1951–2025 with play,
  click or search for a municipality's full series (annual values, 10-year moving average,
  reference mean, trend per decade since 1980).
- **Trends** — Italy's annual anomaly as bars, and a table of 1961–1990 vs 2016–2025 means,
  change and trend per decade by elevation band (lowland, hill, mountain) and by region; click a
  row to highlight it on the map. The ten warmest (or driest) years.
- **Data & method** — source, aggregation, caveats, citation and licences.

## Data

- **ERA5-Land** monthly averaged reanalysis (Copernicus Climate Change Service / ECMWF; Muñoz-Sabater
  et al. 2021, *ESSD* 13, 4349–4383), aggregated to calendar years and to ISTAT 2021 municipal
  boundaries by the author in Google Earth Engine. 1950 excluded (series starts in February).
- ISTAT administrative boundaries, 1 January 2021, simplified for the web; mean elevation per
  municipality from the Copernicus DEM GLO-90; SNAI 2020 inner-area classes.

`data/meta.json` holds names, region, class, population, elevation and the precomputed aggregate
series and trends; `data/v_<variable>.json` the rounded annual municipal values (tenths of a degree,
millimetres). The data were processed by the author as part of a larger municipal geospatial
database; the full pipeline is available on request. No other variables are published here.

Caveats: a reanalysis is a model constrained by observations; its precipitation is roughly 20%
wetter than station data in Italy (read anomalies, not totals), and narrow Alpine valley floors are
averaged with their slopes. 23 small islands outside the land mask have no data.

## Stack

Single `index.html` (no build step), [MapLibre GL JS](https://maplibre.org/) 4.7.1, basemap by
[OpenFreeMap](https://openfreemap.org) (© OpenMapTiles, data © OpenStreetMap contributors).

## Citation

Santangelo, A. E. (2026). *Climate Observatory: temperature, precipitation and snowfall of Italian
municipalities, 1951–2025.* https://agapitosantangelo.github.io/climate/

## Licence

Code: MIT (see `LICENSE`). ERA5-Land: generated using Copernicus Climate Change Service information,
© ECMWF, Copernicus licence. ISTAT boundaries: CC BY 4.0.
