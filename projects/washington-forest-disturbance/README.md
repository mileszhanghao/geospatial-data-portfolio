# Ecological Disturbance Hotspots in Washington Forests (2004–2024)

Final project for GEOG 360 (GIS and Mapping), University of Washington, Autumn 2025. Analysis done in QGIS 3.40.

**Question:** Which Level IV ecoregions and counties in Washington have experienced the greatest cumulative forest disturbance between 2004 and 2024?

By summarizing WA Department of Natural Resources (DNR) Forest Health Aerial Survey data by both ecological regions and counties, I identify "hotspots" where disturbance is highly concentrated and compare patterns across the state.

## Data

- **Forest Health Aerial Survey – All Years** (WA DNR): polygon footprints of observed forest disturbance from wildfire, insects, disease and storms.
- **Level IV Ecoregions** (EPA / WA DNR): fine-scale ecological regions across Washington.
- **Washington County Boundaries** (WA DNR).

All layers were reprojected to EPSG:2927 (Washington State Plane) to support accurate area calculations.

## Method

1. **Filter.** An attribute query selected aerial survey polygons with survey year ≥ 2004 (`FH_2004plus`).
2. **Clean.** Fix Geometries repaired invalid polygons that would break later tools (`FH_2004plus_fixed`).
3. **Measure.** The Field Calculator added `area_km2`, each polygon's area in square kilometres.
4. **Summarize by ecoregion.** Join attributes by location (summary), input `wa_eco_l4`, predicate *intersects*, sum and count of `area_km2` → `eco_forest_disturbance`.
5. **Flag hotspots.** Basic statistics for fields on the summed area; ecoregions at or above the third quartile (Q3) are flagged as high-disturbance hotspots and outlined in red.
6. **Summarize by county.** The same join at the county scale → `county_forest_disturbance`, mapped with a graduated colour scheme.

## Results

### Ecoregion hotspots

Across **271 Level IV ecoregions** with disturbance data, summed disturbed area for 2004–2024 is about 79,761 km². The distribution is strongly skewed:

| Statistic | Disturbed area per ecoregion |
|---|---|
| Mean | 294.3 km² |
| Median | 17.5 km² |
| Minimum | 0.001 km² |
| Maximum | 3,553.2 km² |
| Q1 / Q3 | 1.60 km² / 231.8 km² |

Three-quarters of ecoregions have less than about 232 km² of disturbance, while a small minority carry very large footprints. Using Q3 as the cut-off, **68 ecoregions (≈25%)** qualify as high-disturbance hotspots.

![Ecological disturbance hotspots by Level IV ecoregion, 2004–2024](figures/ecoregion_hotspots.png)

*Figure 1. Ecoregions shaded by total disturbed area; red outlines mark ecoregions at or above the third quartile.*

Hotspots cluster in specific forested belts: the North Cascades and Okanogan highlands, parts of the Eastern Cascades, and some highly disturbed lowland ecoregions. Coastal and Puget Sound lowlands mostly fall in the lowest two classes (under 100 km²).

### County-level disturbance

**36 counties** have disturbance totals. Summed disturbed area is 29,780 km²:

| Statistic | Disturbed area per county |
|---|---|
| Mean | 827.2 km² |
| Median | 413.5 km² |
| Minimum | 16.4 km² |
| Maximum | 3,876.8 km² |
| Q1 / Q3 | 259.4 km² / 760.9 km² |

High-disturbance counties include Snohomish, Pierce, King, Thurston, Okanogan and Chelan. San Juan, Adams, Franklin and Island sit near the bottom.

![Total forest disturbance by county, 2004–2024](figures/county_disturbance.png)

*Figure 2. Darker shades indicate higher cumulative disturbed area.*

## Discussion

A small set of ecoregions and counties carry a disproportionate share of disturbance, while many areas remain lightly affected. The pattern likely reflects the interaction of fire-prone forests, changing climate and long-term management history. Counties with the highest loads are candidates for restoration, fuel reduction and continued monitoring; low-disturbance regions may serve as reference areas.

## Limitations

- Aerial surveys capture only visible disturbance, and all disturbance types are combined into one area metric.
- Survey polygons from different years can overlap the same ground, so "cumulative disturbed area" counts repeat disturbance more than once.
- The *intersects* join adds a polygon's full area to every region it touches, so polygons that cross a boundary are counted in each region. This is likely why the ecoregion total (79,761 km²) is larger than the county total (29,780 km²). Clipping polygons to each region (Intersection) before summing, and dissolving by year, would give exact per-region areas.
- The scale bars on both maps are labelled in km but measured in metres.
