# Data sources

Sources for the interactive map **Toluca and Metepec Changes in Land Use, 2000–2022** (`index.html`).
The map covers the municipalities of Toluca and Metepec, Estado de México, Mexico.

## Data shown on the map

| Layer | Source | Years used | Resolution | Licence |
|---|---|---|---|---|
| Land use, in all three views | GLC_FCS30D, global land-cover maps made from Landsat satellite images | 2000 to 2022, every year | 30 m | CC BY 4.0 |
| Municipal boundaries | INEGI municipal boundaries, from the `mexico-geojson` repository (2023 edition) | 2023 | Vector | Repository: MIT |

### Land use: GLC_FCS30D

- **Dataset:** Liu, L., Zhang, X., & Li, Z. (2025). *GLC_FCS30D: the first global 30-m land-cover dynamic monitoring product with fine classification system from 1985 to 2022* (v2). Zenodo. https://doi.org/10.5281/zenodo.15063683
- **Paper:** Zhang, X., Zhao, T., Xu, H., Liu, W., Wang, J., Chen, X., & Liu, L. (2024). GLC_FCS30D: the first global 30 m land-cover dynamics monitoring product with a fine classification system for the period from 1985 to 2022 generated using dense-time-series Landsat imagery and the continuous change-detection method. *Earth System Science Data*, 16, 1353–1381. https://doi.org/10.5194/essd-16-1353-2024
- **File used:** the annual tile `W100N20` in `GLC_FCS30D_19852022maps_W95-W100.zip`

### Boundaries

- **Repository:** Phantom Insights, *Mexico GeoJSON files*. https://github.com/PhantomInsights/mexico-geojson
- **File used:** `2023/states/México.json`
- **Origin:** the repository says its files come from CONABIO shapefiles. The municipal codes and names are those of INEGI, Mexico's national statistics institute.

## Changes made to the data

1. The land-cover maps were clipped to the two municipalities and reprojected to UTM zone 14N (EPSG:32614) on a 30 m grid, using nearest-neighbour resampling. One pixel is 0.09 ha.
2. The detailed classes were combined into six groups:

   | Group on the map | GLC_FCS30D class codes |
   |---|---|
   | Built-up | 190 |
   | Cropland | 10, 11, 12, 20 |
   | Forest | 51, 52, 61, 62, 71, 72, 81, 82, 91, 92 |
   | Shrub and grass | 120, 121, 122, 130, 140, 150, 152, 153 |
   | Wetland and water | 181 to 187, 210 |
   | Bare | 200, 201, 202, 220 |

3. **Correction on the Nevado de Toluca.** The source maps about 283 to 350 ha of bare volcanic rock as built-up. In Toluca, built-up pixels south of 19.17° N were changed to bare land.
4. The yearly maps were compressed and stored inside `index.html`, so the page needs no separate data file.

## Datasets used only as checks

These are **not shown on the map**. They were used in the accompanying study to test its results, including the volcano correction.

| Dataset | Measures | Citation | Licence |
|---|---|---|---|
| GISA-new | First year each pixel was built on | Ren, H., Huang, X., Yang, J., & Zhou, G. (2024). *Improving 30-meter global impervious surface area (GISA) mapping: New method and dataset*. Zenodo. https://doi.org/10.5281/zenodo.14848113 | CC BY 4.0 |
| GACED30 | Yearly cropland | Chen, S., Liao, Y., Bai, Y., Wang, J., & Gong, P. (2026). *Global 30-m Annual Cropland Extent Dynamics (GACED30)* (v1). Zenodo. https://doi.org/10.5281/zenodo.18199675 | CC BY 4.0 |
| GUBAD | Urban boundaries every five years | Gunasekera, D., Sun, Z., Du, W., Gao, J., Zhang, Y., Zhou, Y., Ndugwa, R., & Guo, H. (2026). *Global Urban Built-up Area Dataset (GUBAD) for Cities with Populations Exceeding 300,000 (2000–2025)* (v1.0). Zenodo. https://doi.org/10.5281/zenodo.20051123 | CC BY 4.0 |

## Limits

- The land-cover maps are satellite classifications, not a ground survey. Their authors report about 81% global accuracy for the basic classes. Accuracy was not measured separately for Toluca and Metepec.
- Individual pixels can be wrong. Municipal totals and broad patterns are more reliable than any single 30 m square.
- "Built-up" means land covered by buildings, roads and other hard surfaces. It is not legal zoning or planned land use.

## Reuse

The CC BY 4.0 licence allows sharing and adaptation if you credit the authors, link to the licence (https://creativecommons.org/licenses/by/4.0/) and say what was changed. Please keep this file with the map.
