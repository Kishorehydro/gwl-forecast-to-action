<img src="docs/figures/underground.svg" alt="The ground cut open: seven wells reach down to a slowly falling water table" width="100%">

<h3 align="center"><a href="https://kishorehydro.github.io/gwl-forecast-to-action/">Open the live map →</a></h3>

## Start with one well

<img src="docs/figures/one-well.svg" alt="Depth to water in one well before every monsoon since 1988, the record of 11.5 m in 2018, and a forecast of 11.7 m for 2026" width="100%">

This well is in Bara Banki, Uttar Pradesh. Around 1990 its water stood five or six metres down before the monsoon. Lately it has been closer to ten. In November 2025 it was already at 10.2 m, with the dry months still ahead.

So would the next pre-monsoon reading be the deepest ever? My answer was a 56% chance. The best single guess is 11.7 m, just past the 2018 record, but anything from 9.2 to 14.4 m would not surprise me. That is what a useful forecast looks like to me: a number, a range, and no pretending to be sure.

## Then ask <!-- auto:wells -->10,942<!-- /auto --> wells

<!-- auto:map -->
<a href="https://kishorehydro.github.io/gwl-forecast-to-action/#watch"><img src="docs/figures/wells-to-watch.webp" alt="Glowing map of India stepping through the next four forecast seasons. Every dot is a well, brighter where a record low is more likely. The well with the highest chance in each season is named, with its history and forecast. January 2027: Sithal 91%; March to May 2027: Kothaguru 96%; August 2027: Bhojowali 87%; November 2027: Budh Singh Wala 86%." width="100%"></a>
<!-- /auto -->

Every dot is a monitoring well, and the brighter it burns, the more likely a record low. Each season stops at the well with the highest chance.

<!-- auto:story -->
The strongest claim is for March to May 2027: **Kothaguru**, in Bathinda district, Punjab. In 2012 its March to May water level stood at 19.0 m, and the deepest March to May reading so far is 30.5 m, in 2023. In November 2025 it was already at 34.4 m. I put the chance of a new record at 96%.

That is a strong claim, so I checked how such claims did before. In past March to May tests, wells given a chance of about 92% reached a record low 96% of the time (226 forecasts).
<!-- /auto -->

Click the map to open any well and see its full history.

I ask each well the same three things: how deep are you now, how much do you usually drop by the target season, and how are your neighbours doing? I also fit a simple groundwater model to each well, in which its level is a fading memory of past rain and evaporation. Four methods learn each season from the wells' own past, and a fifth learns all four seasons together. A new method or mix replaces the one in use only if its gain in past tests is unlikely to be chance.

<!-- auto:sky -->The newest public readings are from November 2025. So the forecast also uses the weather since then, up to November 2026: rain, evaporation, temperature and soil moisture, each against the same months of earlier years. In the tests below, the readings are just as old and the weather just as new as they are now.<!-- /auto -->

Averaged over a district or a river basin, the chance of a record low becomes one of four levels:

**very high** (25% or more) · **high** (15 to 25%) · **raised** (8 to 15%) · **lower** (under 8%)

Areas with fewer than five forecast wells get no level. A blank means I do not know. It does not mean safe.

## Was it right?

I went back to every season since 2012, hid what came later, and forecast it again.

<!-- auto:levels -->
<img src="docs/figures/hundred-wells.svg" alt="Of a hundred wells, this many hit a record low, by level of their district: 40.8 in very high; 17.1 in high; 10.2 in raised; 4.9 in lower" width="100%">
<!-- /auto -->

Here is how the forecasts did, and how much of the error of a simple rule (today's level plus the usual change) they removed, measured with the Brier score:

<!-- auto:table -->
| From November 2025, and weather to November 2026, looking ahead to | Riskiest tenth of wells: hit a record low | All other wells | Error removed |
|---|---|---|---|
| January 2027 | 37% | 6% | 14% |
| March to May 2027 | 46% | 7% | 15% |
| August 2027 | 34% | 6% | 8% |
| November 2027 | 34% | 6% | 10% |

August 2027 and November 2027 depend on a monsoon nobody had seen when the forecast was made.
<!-- /auto -->

## And now the harder test

Testing on the past is easy to get wrong without noticing. So every forecast is sealed on the day I issue it: the file is kept with its SHA-256 code, and nothing in it can be changed later without the code changing too. The sealed files for India are in [`forecasts/`](forecasts), so you can work out the codes yourself. When the true readings arrive, the score is worked out and added here, good or bad.

<!-- auto:sealed -->
43 forecasts are sealed so far, 15 of them for periods that were not over when I issued them. None can be scored yet, because the true readings have not been published.
<!-- /auto -->

## What I tried that made no real difference

**Rain and GRACE.** I tested both for the pre-monsoon forecast. Once a well's November level is known, neither rainfall nor GRACE water storage improved it. That holds only while the reading is fresh. When it is a year old, the weather since then does help, and the forecasts above use it.

**Crop greenness.** Satellite greenness of the fields (NOAA, 1982 to 2026) added nothing once rain, evaporation and soil moisture were known.

**Bigger networks.** LSTM, BiLSTM, Transformer, Informer and Mamba all ended within about half a percentage point of plain boosted trees. When such different models stop at the same place, I suspect the data and not the model. Measured pumping and well depths would probably teach us more than one more architecture.

## Beyond India

Germany reads its wells every month, Australia about every quarter, Taiwan once a year. Forcing them onto one calendar would be wrong, so each country keeps its own. I tried 27 countries besides India. In 14 of them the method beat the best simple rule for at least one period. A few passed only narrowly, and with about 80 tests some of those may be luck.

The forecasts for France, the United Kingdom, Belgium, Australia and the Netherlands run into 2027. They were fixed on 30 December 2026. If they turn out wrong, you will be able to see it.

## And 2050?

That is a different question, and I trust the answer less. <!-- auto:ssp -->With pumping held at its recent level, five climate models put India's pre-monsoon water level around 2050 on average 0.3 m deeper under SSP1-2.6 (from 0.2 m shallower to 0.6 m deeper) and 1.0 to 1.3 m deeper under the three higher pathways. The models disagree too much to rank those three.<!-- /auto --> I could check the response to climate only ten years ahead. Beyond that it is extrapolation.

## Please read this before you use the map

- **It is research, not an official warning.** Do not decide where or how deep to drill from it.
- **A record low is not a dry well.** The public data do not include well depths.
- **India's readings reach the public about a year late.** <!-- auto:delay -->The Indian forecasts here start from November 2025 readings and add the weather up to November 2026. What the wells did in between is estimated, not measured.<!-- /auto -->
- **About one reading in five never arrives,** more often where I had forecast a high risk. If wells go unread because they are dry, the real picture is worse than mine.
- **It works best in the north-west** and only modestly in the hard-rock areas of central, western and southern India.

## Take the data

Every area at high or very high level is in one small file:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Kishorehydro/gwl-forecast-to-action/main/data/alerts.csv"
a = pd.read_csv(url)

worst = a[(a.layer == "district") & (a.season == "March to May 2027") & (a.level == "very high")]
print(worst[["area", "wells", "chance_record_low", "forecast_depth_m"]])
```

The column `rests_on_few_wells` marks areas with fewer than ten wells, or whose level changes when one well is left out. There is also `data/alerts.json`, and the full history of every forecast well is in `data/h/`. The map itself is `index.html` with the files in `data/`; download the folder and it works offline. The forecasting code is not here yet.

If you use the same source, one warning: many Indian values for May and August 2025 repeat older readings of the same well. I left both months out.

## Credit where it is due

None of this exists without the people who walk to these wells and lower a tape. Their readings come from the Central Ground Water Board and the national agencies of other countries, through [IGRAC's Global Groundwater Monitoring Network](https://doi.org/10.58154/6Z0Y-DA34). India's are CC BY 4.0; a few other agencies have different terms. River basins: India-WRIS. Weather: NASA POWER (MERRA-2). Climate: ERA5 and CMIP6. Pumping: WaterGAP. India's outline comes from a shapefile whose original source I have not been able to confirm. Other borders are from Natural Earth. All borders are for orientation only.

## Using this work

The web page code is under the [MIT licence](LICENSE). My text, figures and forecasts are under [CC BY 4.0](LICENSE-CC-BY-4.0.txt): use them for anything, but say where they came from. The world forecasts and the map boundaries are not covered. [SOURCES.md](SOURCES.md) lists every agency and its terms.

---

**Nabakishor Garai**, PhD researcher, Department of Civil Engineering, IIT Roorkee
If you know the wells in your area and my map looks wrong there, write to me: nabakishor_g@ce.iitr.ac.in
To cite this work, use the "Cite this repository" button.
