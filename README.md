<img src="docs/figures/underground.svg" alt="The ground cut open: seven wells reach down to a slowly falling water table" width="100%">

<h3 align="center"><a href="https://kishorehydro.github.io/gwl-forecast-to-action/">Open the live map →</a></h3>

## Start with one well

<img src="docs/figures/one-well.svg" alt="Depth to water in one well before every monsoon since 1988, the record of 11.5 m in 2018, and a forecast of 11.7 m for 2026" width="100%">

This well is in Bara Banki, Uttar Pradesh. Around 1990 its water stood five or six metres down before the monsoon. Lately it has been closer to ten. In November 2025 it was already at 10.2 m, with the dry months still ahead.

So would the next pre-monsoon reading be the deepest ever? My answer was a 56% chance. The best single guess is 11.7 m, just past the 2018 record, but anything from 9.2 to 14.4 m would not surprise me. That is what a useful forecast looks like to me: a number, a range, and no pretending to be sure.

## Then ask <!-- auto:wells -->10,942<!-- /auto --> wells

<!-- auto:map -->
<a href="https://kishorehydro.github.io/gwl-forecast-to-action/#watch"><img src="docs/figures/wells-to-watch.webp" alt="Glowing map of India stepping through the next four forecast seasons. Every dot is a well, brighter where a record low is more likely. The well with the highest chance in each season is named, with its history and forecast. January 2026: Sithal 89%; March to May 2026: Kothaguru 95%; August 2026: Bhojowali 90%; November 2026: Kothaguru 71%." width="100%"></a>
<!-- /auto -->

Every dot is a monitoring well, and the brighter it burns, the more likely a record low. Each season stops at the well with the highest chance.

<!-- auto:story -->
The strongest claim is for March to May 2026: **Kothaguru**, in Bathinda district, Punjab. In 2012 its March to May water level stood at 19.0 m, and the deepest March to May reading so far is 30.5 m, in 2023. In November 2025 it was already at 34.4 m. I put the chance of a new record at 95%.

That is a strong claim, so I checked how such claims did before. In past March to May tests, wells given a chance of about 92% reached a record low 95% of the time (247 forecasts).
<!-- /auto -->

Click the map to open any well and see its full history.

I ask each well the same three things: how deep are you now, how much do you usually drop by the target season, and how are your neighbours doing? Four methods learn from the wells' own past, and their answers are combined.

Averaged over a district or a river basin, the chance of a record low becomes one of four levels:

**very high** (25% or more) · **high** (15 to 25%) · **raised** (8 to 15%) · **lower** (under 8%)

Areas with fewer than five forecast wells get no level. A blank means I do not know. It does not mean safe.

## Was it right?

I went back to every season since 2012, hid what came later, and forecast it again.

<!-- auto:levels -->
<img src="docs/figures/hundred-wells.svg" alt="Of a hundred wells, this many hit a record low, by level of their district: 38.5 in very high; 16.4 in high; 10.1 in raised; 4.5 in lower" width="100%">
<!-- /auto -->

Here is how the forecasts did, and how much of the error of a simple rule (today's level plus the usual change) they removed, measured with the Brier score:

<!-- auto:table -->
| From November 2025, looking ahead to | Riskiest tenth of wells: hit a record low | All other wells | Error removed |
|---|---|---|---|
| January 2026 | 42% | 4% | 12% |
| March to May 2026 | 47% | 6% | 15% |
| August 2026 | 34% | 6% | 9% |
| November 2026 | 32% | 6% | 7% |

August 2026 and November 2026 depend on a monsoon nobody had seen when the forecast was made.
<!-- /auto -->

## And now the harder test

Testing on the past is easy to get wrong without noticing. So every forecast is sealed on the day I issue it: the file is kept with its SHA-256 code, and nothing in it can be changed later without the code changing too. When the true readings arrive, the score is worked out and added here, good or bad.

<!-- auto:sealed -->
35 forecasts are sealed so far, 7 of them for periods that had not begun when I issued them. None can be scored yet, because the true readings have not been published.
<!-- /auto -->

## What I tried that made no real difference

**Rain and GRACE.** I tested both for the pre-monsoon forecast. Once a well's November level is known, neither rainfall nor GRACE water storage improved it.

**Bigger networks.** LSTM, BiLSTM, Transformer, Informer and Mamba all ended within about half a percentage point of plain boosted trees. When such different models stop at the same place, I suspect the data and not the model. Measured pumping and well depths would probably teach us more than one more architecture.

## Beyond India

Germany reads its wells every month, Australia about every quarter, Taiwan once a year. Forcing them onto one calendar would be wrong, so each country keeps its own. I tried 27 countries besides India. In 14 of them the method beat the best simple rule for at least one period. A few passed only narrowly, and with about 80 tests some of those may be luck.

The forecasts for France, the United Kingdom, Belgium, Australia and the Netherlands run into 2027. They were fixed on 30 December 2026. If they turn out wrong, you will be able to see it.

## And 2050?

That is a different question, and I trust the answer less. <!-- auto:ssp -->With pumping held at its recent level, five climate models put India's pre-monsoon water level around 2050 on average 0.3 m deeper under SSP1-2.6 (from 0.2 m shallower to 0.6 m deeper) and 1.0 to 1.3 m deeper under the three higher pathways. The models disagree too much to rank those three.<!-- /auto --> I could check the response to climate only ten years ahead. Beyond that it is extrapolation.

## Please read this before you use the map

- **It is research, not an official warning.** Do not decide where or how deep to drill from it.
- **A record low is not a dry well.** The public data do not include well depths.
- **India's readings reach the public about a year late.** <!-- auto:delay -->The Indian forecasts here start from November 2025, so their seasons had passed when I issued them. They are a sealed test, to be scored when the true levels are published.<!-- /auto -->
- **About one reading in five never arrives,** more often where I had forecast a high risk. If wells go unread because they are dry, the real picture is worse than mine.
- **It works best in the north-west** and only modestly in the hard-rock areas of central, western and southern India.

## Take the data

Every area at high or very high level is in one small file:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Kishorehydro/gwl-forecast-to-action/main/data/alerts.csv"
a = pd.read_csv(url)

worst = a[(a.layer == "district") & (a.season == "March to May 2026") & (a.level == "very high")]
print(worst[["area", "wells", "chance_record_low", "forecast_depth_m"]])
```

There is also `data/alerts.json`, and the full history of every forecast well is in `data/h/`. The map itself is `index.html` with the files in `data/`; download the folder and it works offline. The forecasting code is not here yet.

If you use the same source, one warning: many Indian values for May and August 2025 repeat older readings of the same well. I left both months out.

## Credit where it is due

None of this exists without the people who walk to these wells and lower a tape. Their readings come from the Central Ground Water Board and the national agencies of other countries, through [IGRAC's Global Groundwater Monitoring Network](https://doi.org/10.58154/6Z0Y-DA34). India's are CC BY 4.0; a few other agencies have different terms. River basins: India-WRIS. Climate: ERA5 and CMIP6. Pumping: WaterGAP. India's outline comes from a shapefile whose original source I have not been able to confirm. Other borders are from Natural Earth. All borders are for orientation only.

## Using this work

The web page code is under the [MIT licence](LICENSE). My text, figures and forecasts are under [CC BY 4.0](LICENSE-CC-BY-4.0.txt): use them for anything, but say where they came from. The world forecasts and the map boundaries are not covered. [SOURCES.md](SOURCES.md) lists every agency and its terms.

---

**Nabakishor Garai**, PhD researcher, Department of Civil Engineering, IIT Roorkee
If you know the wells in your area and my map looks wrong there, write to me: nabakishor_g@ce.iitr.ac.in
To cite this work, use the "Cite this repository" button.
