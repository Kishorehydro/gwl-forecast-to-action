# Sources and their terms

The licences in this repository cover what I made. They do not change the terms of what I used.

## What is mine to license

| Part | Licence |
|---|---|
| Web page code: `index.html` | MIT, see [LICENSE](LICENSE) |
| README, figures in `docs/figures/`, forecast values in `data/`, except the parts listed below | CC BY 4.0, see [LICENSE-CC-BY-4.0.txt](LICENSE-CC-BY-4.0.txt) |

Please credit: Nabakishor Garai, *GWL forecast to action*, https://github.com/Kishorehydro/gwl-forecast-to-action

## What is not mine to license

| Part | Where it is | Terms |
|---|---|---|
| World forecasts and their input readings | `data/world.js` | The terms of each national or state agency, listed below. I do not add a licence of my own to this file. |
| Readings of Indian wells | `data/h/`, and in `data/meta.js` | Central Ground Water Board through IGRAC, CC BY 4.0. Rounded to 0.1 m; the filled values of May and August 2025 are left out. |
| Outline of India | `data/meta.js`, and drawn in `docs/figures/wells-to-watch.webp` | I have not been able to confirm the original source or licence of this shapefile. Please do not reuse the outline from here. |
| River basin and sub-basin boundaries | `data/L_basin.js`, `data/L_subbasin.js` | India-WRIS. I have not confirmed their terms for reuse. |
| Other country borders | `data/world.js` | Natural Earth, public domain. |

## Groundwater readings

All readings came through IGRAC's Global Groundwater Monitoring Network, downloaded in December 2026. I turned them into forecasts; the agencies have not reviewed or endorsed the result.

> IGRAC (2026) - The Global Groundwater Monitoring Network (GGMN). Retrieved from https://ggmn.un-igrac.org/ (Accessed 29-12-2026). DOI: https://doi.org/10.58154/6Z0Y-DA34

Agencies for the countries on the map, with the licence IGRAC lists for each. Two German sources need care: **Saxony-Anhalt does not allow commercial use, and Mecklenburg-Vorpommern asks for the same licence on adapted work.**

| Country | Agency | Licence |
|---|---|---|
| Australia | Bureau of Meteorology (BOM) | CC BY 4.0 |
| Belgium | Brussels Environment, Water Department | CC BY 4.0 |
| Belgium | Flemish Environment Agency (V12) – Operational Water Management Division – Groundwater Management Service | CC BY 4.0 |
| Belgium | Public Service of Wallonia – Agriculture, Natural Resources and Environment – Environment and Water Department – Groundwater Directorate | CC BY 4.0 |
| Chile | Ministry of Public Works (MOP), General Directorate of Water (DGA) | CC BY 4.0 |
| Cuba | National Institute of Hydraulic Resources (INRH) | CC BY 4.0 |
| Denmark | Geological Survey of Denmark and Greenland (GEUS) | CC BY 4.0 |
| France | French Geological Survey (BRGM) | French Open Licence (Etalab) |
| Germany | Agency for Environment, Nature Conservation and Geology Mecklenburg-Vorpommern (LUNG MV) | **CC BY-SA 3.0** |
| Germany | Bavarian Environment Agency (LfU), Hydrological Service Bavaria (GKD) | CC BY 4.0 |
| Germany | Brandenburg State Office for the Environment (LfU) | Data licence Germany – attribution – version 2.0 |
| Germany | Hessian Agency for Nature Conservation, Environment and Geology (HLNUG) | CC BY 4.0 |
| Germany | Lower Saxony State Agency for Water Management, Coastal Protection, and Nature Conservation (NLWKN) | Data licence Germany – attribution – version 2.0 |
| Germany | Saxon State Office for Environment, Agriculture and Geology (LfULG) | Data licence Germany – attribution – version 2.0 |
| Germany | Senate Department for Mobility, Transport, Climate Protection and Environment Berlin | Data licence Germany - Zero - Version 2.0 |
| Germany | State Agency for Nature, Environment and Climate of North Rhine-Westphalia | Data licence Germany - Zero - Version 2.0 |
| Germany | State Agency for the Environment Schleswig-Holstein (LfU SH) | Data licence Germany – attribution – version 2.0 |
| Germany | State Enterprise for Flood Protection and Water Management of Saxony-Anhalt (LHW) | **CC BY-NC 4.0** |
| Germany | Thuringian State Office for Environment, Mining and Nature Conservation (TLUBN) | Data licence Germany – attribution – version 2.0 |
| India | Central Ground Water Board (CGWB) | CC BY 4.0 |
| Jamaica | Ministry of Economic Growth and Job Creation, Water Resources Authority (WRA) | CC BY 4.0 |
| Netherlands | Geological Survey of the Netherlands | CC BY 4.0 |
| Portugal | Ministry of the Environment and Energy, Portuguese Environment Agency (APA) | CC BY 4.0 |
| South Africa | Ministry of Water and Sanitation, Department of Water and Sanitation (DWS) | CC BY 4.0 |
| Taiwan | Ministry of Economic Affairs (MOEA), Water Resources Agency (WRA) | CC BY 4.0 |
| United Kingdom | British Geological Survey (BGS) | CC BY 4.0 |
| United Kingdom | Scottish Environment Protection Agency (SEPA) | CC BY 4.0 |
| United Kingdom | The Environment Agency (England) | CC BY 4.0 |
| United States | United States Geological Survey (USGS) | CC BY 4.0 |

## Climate and water use, for the 2050 section

ERA5, CMIP6 and WaterGAP. Only summary results are shown here; none of these datasets is included.
