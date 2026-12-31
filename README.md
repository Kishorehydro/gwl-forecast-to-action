<p align="center">
  <img src="docs/figures/readme/hero.svg" alt="GWL forecast to action: where will groundwater reach a record low next, and which areas should prepare first?" width="100%">
</p>

<p align="center">
  <a href="https://kishorehydro.github.io/gwl-forecast-to-action/"><img src="https://img.shields.io/badge/live_map-open-2C7A7B?style=for-the-badge" alt="Live map"></a>
  <a href="data/alerts.csv"><img src="https://img.shields.io/badge/areas_at_risk-csv-C05621?style=for-the-badge" alt="Areas at high vulnerability, CSV"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/cite-this_work-6B46C1?style=for-the-badge" alt="Citation"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/status-experimental-b7791f" alt="Status: experimental">
  <img src="https://img.shields.io/badge/groundwater_data-CC_BY_4.0-5c6a63" alt="Groundwater data: CC BY 4.0">
</p>

> **This is research, not an official warning.** Please do not decide where or how deep to drill from this map.

**Author:** Nabakishor Garai, Department of Civil Engineering, IIT Roorkee

## The idea in one paragraph

Most groundwater maps show what has already happened. By the time a record low appears in a report, the season is over. I wanted to know how much can be said beforehand. If I know a well's level in November, its usual drop by May, and how its neighbours are doing, can I tell which wells will fall deeper than ever before? For many wells the answer is yes, and that is early enough to plan drinking water, crops and shared supply. This repository holds the public map and the data behind it.

<p align="center">
  <a href="https://kishorehydro.github.io/gwl-forecast-to-action/"><img src="docs/figures/readme/page.png" alt="The live map: Indian sub-basins coloured by vulnerability, with the reason for the chosen area" width="100%"></a>
</p>

On the map you can switch between districts, river basins and sub-basins, compare up to five areas, see why an area got its level, and copy a short alert text for it.

## How it works

<p align="center"><img src="docs/figures/readme/workflow.svg" alt="Workflow from well readings to a sealed forecast, a later score, and vulnerability levels" width="100%"></p>

An area's level is the average chance that its wells go deeper than in the same season of **any** earlier year on their record. Very high means 25% or more, high 15 to 25%, raised 8 to 15%. An area with fewer than five forecast wells gets no level. That is missing information, not good news.

## Does it work?

I hid the future and forecast every past season from earlier years only.

<p align="center"><img src="docs/figures/readme/levels.svg" alt="Very high districts: 38.5% of wells reached a record low; high 16.4%, raised 10.1%, lower 4.5%" width="100%"></p>

| Forecast made in November for | Riskiest tenth of wells at a record low | All other wells | Error below a simple rule |
|---|---|---|---|
| January | 42% | 4% | 12% |
| March to May | 47% | 6% | 15% |
| August | 34% | 6% | 9% |
| November, a year ahead | 32% | 6% | 7% |

The simple rule is today's level plus the usual seasonal change. August and November are harder because nobody knows the coming monsoon.

<details>
<summary>🔵 <b>What did not help</b></summary>
<br>

- **Rainfall and GRACE.** Once the November level is known, neither improves the May forecast.
- **Bigger models.** I compared a random forest, ANN, LSTM, BiLSTM, Transformer, Informer and Mamba with boosted trees on the same 93,796 forecasts. The best single model removed 14.6% of the error, boosted trees 14.3%, and a combination of all eight 15.3%. The limit seems to be the data and not the algorithm.

</details>

<details>
<summary>🟢 <b>Other countries, each on its own calendar</b></summary>
<br>

Germany reads its wells monthly, Australia about every quarter, Taiwan once a year. One calendar for all would be wrong, so each country gets its own. Of 27 countries I tried besides India, 14 beat the best simple rule for at least one period: Australia, Belgium, Chile, Cuba, Denmark, France, Germany, Jamaica, the Netherlands, Portugal, South Africa, Taiwan, the United Kingdom and the United States. A few of these passed only narrowly and may be luck.

Forecasts for France, the United Kingdom, Belgium, Australia and the Netherlands reach into 2027. They were fixed on 30 December 2026 and will be scored when the readings come in.

</details>

<details>
<summary>🟠 <b>What could happen by 2050 (SSPs)</b></summary>
<br>

Average change of the pre-monsoon level at India's monitored wells around 2050, from four CMIP6 models, with pumping kept at its recent level:

| Pathway | Mean | Range |
|---|---|---|
| SSP1-2.6 | 0.2 m deeper | 0.2 m shallower to 0.4 m deeper |
| SSP2-4.5 | 1.1 m deeper | 0.4 to 1.8 m |
| SSP3-7.0 | 1.3 m deeper | 0.5 to 2.0 m |
| SSP5-8.5 | 1.4 m deeper | 0.9 to 2.1 m |

I could test the response to climate only up to ten years ahead. Treat 2050 as an extrapolation.

</details>

<details>
<summary>⚠️ <b>What it cannot tell you</b></summary>
<br>

- **Whether a well will run dry.** The public data have no well depths. A record low is a warning sign, not a dry well.
- **What is happening today in India.** Public readings arrive about a year late. The present Indian forecasts start from November 2025, so their seasons were already over when I issued them. They are a sealed test of the method.
- **About one outcome in five.** Those readings are missing, and more often where the risk was high. If wells go unread because they are dry, the risk is understated.
- **Much about hard-rock areas.** Skill is highest in the north-west and low in central, western and southern India.

</details>

## What is in this repository

```
index.html              the map, one page, no server needed
data/                   districts, basins, wells, other countries
data/alerts.csv, .json  areas at high or very high vulnerability, free to read by machine
docs/figures/readme/    figures of this page
CITATION.cff            how to cite
```

The forecasting code is not here yet.

## Data and thanks

Groundwater readings come from the Central Ground Water Board and the national agencies of other countries, shared through [IGRAC's Global Groundwater Monitoring Network](https://doi.org/10.58154/6Z0Y-DA34) under CC BY 4.0. I am grateful to the people who go out and measure these wells. River basins are from India-WRIS, climate from ERA5 and CMIP6, irrigation pumping from WaterGAP. India's outline comes from the shapefile I use in my own work; other borders are from Natural Earth and are for orientation only.

One thing to watch if you use the same data: many Indian values for May and August 2025 repeat older readings of the same well. I left both months out.

## Contact

If you work with groundwater in the field and something here looks wrong for your area, please tell me. That is the most useful feedback I can get: nabakishor_g@ce.iitr.ac.in
