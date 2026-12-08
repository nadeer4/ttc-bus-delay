# Mapping TTC Bus Delay Hotspots (2014–2025)

**Where, why and when Toronto's buses get delayed: 768,187 delay incidents, 12 years, one map.**

![108 bus delay hotspot zones in Toronto, coloured by their main cause of delay](images/fig_0_hotspot_map.png)

The TTC runs more than 2,100 buses and logs about **170 bus delay incidents every day**. The log is public, but it is hard to use. Twelve years arrive as 12 files in two different formats. Locations are free text (`FINCH STN`, `FSTN`, `FINCH STATION`), and the incident labels change over time.

I built a complete pipeline that turns this log into answers a service planner can act on:

| Question | Method | Notebook |
|---|---|---|
| Can 12 years of messy logs be made comparable? | Schema harmonization, incident-code mapping, automatic data checks | [01_data_cleaning](notebooks/01_data_cleaning.ipynb) |
| **Where** do delays pile up, and is that changing? | Location-name cleaning, geocoding, weighted **DBSCAN** on haversine distance | [02_delay_hotspots](notebooks/02_delay_hotspots.ipynb) |
| **Why** do delays happen at each hotspot? | Chi-square + Cramér's V, **k-means** on cause profiles | [03_delay_causes](notebooks/03_delay_causes.ipynb) |
| **When**, and is it getting better or worse? | **STL** decomposition, **segmented regression** with HAC errors, **interrupted time series** | [04_delay_trends](notebooks/04_delay_trends.ipynb) |

## Key findings

**1. A small part of the network holds most of the delay.** 108 hotspot zones (clusters of locations within 400 m of each other) hold **77% of all mapped delay minutes**. Subway-station bus terminals lead: Kennedy, Eglinton, Scarborough Centre, Finch, Warden and Kipling.

**2. The hotspots are spreading out.** The number of hotspot zones rose from **96 in 2014 to 133 in 2025**. Over the same period, the top 10 zones' share of delay fell from **36% to 27%**. Zones that were not hotspots in 2014 now hold **24% of hotspot delay**, mostly in Scarborough and the north-west.

![Hotspots are spreading out](images/fig_3_hotspot_spread_2014_2025.png)

**3. Different hotspots have different problems.** The cause mix differs significantly between zones (χ² = 39,076, p < 0.001, Cramér's V = 0.16). K-means sorts the zones into 4 profiles:

| Zone profile | Zones | Share of hotspot delay | Typical places |
|---|---|---|---|
| Bus reassigned-heavy | 36 | 66% | Big subway terminals (Kennedy, Eglinton, Finch) |
| Mechanical-heavy | 43 | 24% | Lawrence & Pine, Lawrence West, Pioneer Village, Finch West |
| Diversion-heavy | 15 | 5% | Bay & Front, Keele & Wilson, Steeles & Yonge |
| Operations & other-heavy | 14 | 5% | Coxwell, Yorkdale, St George, Ellesmere & Kennedy |

Since 2014–2016, delay grew fastest in the diversion-heavy zones (index **176**), the operations-heavy zones (**144**) and the mechanical-heavy zones (**127**). The big-station zones fell to **72**.

**4. The pre-COVID improvement has stopped.** From 2014 to 2019, incidents with a delay fell **6.0% a year** (p = 0.001), and fewer breakdowns drove most of that fall. Since 2022, the logged incidents have grown 4.7% a year, but that rise comes from zero-minute records, a logging change. Real delay has been **flat at about the 2019 level** (+0.8% a year, p = 0.73).

![Segmented trend](images/fig_ts_05_segmented_trend.png)

**5. The worst times have moved.** Before COVID, delays peaked at **6 am** (buses leaving the garages) and in **February**. They now peak around **4 pm** and in **July and August**. Medical incidents have **nearly tripled**, from 4 to 11 a day, which makes them the fastest-growing cause.

![When delays happen](images/fig_ts_06_hour_day_heatmap.png)

**6. Kennedy became #1 after the Line 3 closure.** The Scarborough RT closed in July 2023, and shuttle buses replaced it. An interrupted time series shows no sudden jump at the closure (p = 0.51). Instead, Kennedy's share of station delay has grown **1.5 points a year faster** since then (p = 0.044), from **6.1% to 10.8%**.

![Kennedy and the Line 3 closure](images/fig_ts_10_kennedy_line3.png)

### What I would tell the TTC
- **Start with Kennedy.** Review how buses and operators are pulled onto the Line 3 shuttles. Mechanical incidents are still 43% of Kennedy's records.
- **Watch the growing zones, not only the 2014 list.** Coordinate detours with City road work in the diversion-heavy zones, and review fleet reliability on routes serving the mechanical-heavy zones.
- **Plan for summer afternoons.** Spare buses and operators matter most between 2 pm and 6 pm in July and August.
- **Log delays consistently.** Zero-minute records, the 2020 label change and the 2025 code system all make trends harder to read.

## How the analysis works

<details>
<summary><b>Data cleaning (notebook 01)</b></summary>

- Loads 11 yearly Excel workbooks (2014–2021 have one sheet per month) and the 2025 CSV, and maps about 15 column-name variants onto one schema.
- Maps 33 incident spellings and 40 new 2025 incident codes onto **14 incident groups** that compare across years.
- Cleans times, splits route numbers from names and classifies routes by type (regular, express, Blue Night, shuttle…). It also standardizes directions (`N/B`, `Northbound`, `B/W'S` → N/S/E/W/B) and vehicle numbers.
- Removes 1,752 duplicate rows and 488 rows with impossible delays, leaving **768,187 incidents**. The notebook stops on its own if any check fails.
</details>

<details>
<summary><b>Hotspot detection (notebook 02)</b></summary>

- **Delay minutes:** `999` placeholders count as missing, delays are capped at the 99th percentile (200 min), and diversions are left out of the sums because they measure detour length, not lateness.
- **Location cleaning:** station nicknames and 4-letter codes are resolved, and intersections are sorted so `B AND A` matches `A AND B`. This reduces 107,336 raw names to 74,568.
- **Geocoding:** 1,357 locations have 50+ incidents (73% of delay). Of these, **1,084 are placed (94% of their delay)**:
  - intersections via the City of Toronto intersection file
  - stations and loops via the TTC stop list
  - the rest via OpenStreetMap, cached so the notebook runs offline
- **Clustering:** DBSCAN with haversine distance, weighted by delay minutes. A zone needs 10,000 delay minutes within 400 m. A sensitivity table (300–500 m and 5,000–20,000 minutes) shows the result is stable: any radius from 300 to 500 m gives 106–110 zones.
- Each year is clustered separately with the same *share* of that year's delay, so busy and quiet years compare fairly.
</details>

<details>
<summary><b>Cause profiles (notebook 03)</b></summary>

- The TTC renamed several categories in 2020. The 14 incident groups are therefore combined into **5 causes recorded the same way in all 12 years**: Mechanical, Bus reassigned, Diversion, Medical, and Operations & other.
- The cause shares are standardized, and K is chosen by silhouette score and the elbow plot (K = 4, silhouette 0.28). The profiles overlap, so they are a summary, not hard categories.
- Yearly zones are compared with **that year's** average before being assigned, because the system-wide cause mix shifted a lot.
</details>

<details>
<summary><b>Time series (notebook 04)</b></summary>

- **Data check first:** July and August 2021 were only partly logged (17 routes instead of about 185). They are set to missing, not zero, and 2021 totals are scaled from 10 to 12 months.
- **STL** separates the long-run trend from the seasonal pattern.
- **Segmented regression** on log rates per day estimates the trend before COVID and after COVID, with month-of-year effects and Newey–West (HAC) standard errors.
- **Interrupted time series** for Kennedy uses its *share* of station delay, so city-wide changes (weather, staffing, logging) cancel out.
- **Hotspot persistence:** every year is re-clustered and checked against the 2014 hotspots.
</details>

### Limitations
- The counts are not normalized by trips or ridership, so a busy station looks worse partly because it serves more buses.
- The cause labels changed in 2020 and 2025, and the combined causes trade detail for comparability.
- Locations with fewer than 50 incidents, or with names that could not be matched, are not on the map.
- The Kennedy result is strong timing evidence, not proof: there are only 17 months of data before the closure.

## Project structure

```
ttc-bus-delay-hotspots/
├── notebooks/
│   ├── 01_data_cleaning.ipynb     raw yearly files → one clean table
│   ├── 02_delay_hotspots.ipynb    where: location cleaning, geocoding, DBSCAN
│   ├── 03_delay_causes.ipynb      why: cause profiles, k-means
│   └── 04_delay_trends.ipynb      when: STL, segmented regression, ITS
├── data/
│   ├── raw/                       original TTC files (not included, see data/README.md)
│   ├── processed/                 cleaned dataset (.csv.gz) and incident lookup tables
│   └── reference/                 intersections, TTC stops, cached OpenStreetMap lookups
├── outputs/                       hotspot zones, cause groups, time-series tables
├── images/                        all figures
└── requirements.txt
```

## Run it yourself

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

The cleaned dataset is included (`data/processed/`, 20 MB compressed), so notebooks **02 → 03 → 04** run straight away, in that order, in about a minute in total. To rebuild the cleaned data from scratch, download the raw files as described in [data/README.md](data/README.md), then run notebook 01.

**Tools:** Python · pandas · scikit-learn (DBSCAN, k-means) · statsmodels (STL, OLS with HAC) · SciPy · matplotlib

## Data

- [TTC Bus Delay Data](https://open.toronto.ca/dataset/ttc-bus-delay-data/), City of Toronto Open Data
- [Intersection File](https://open.toronto.ca/dataset/intersection-file-city-of-toronto/), City of Toronto Open Data
- [TTC Routes and Schedules](https://open.toronto.ca/dataset/ttc-routes-and-schedules/) (stop locations), City of Toronto Open Data

City of Toronto data is used under the [Open Government Licence – Toronto](https://open.toronto.ca/open-data-licence/). The remaining coordinates come from © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

## About this project

This is a personal project. I chose it because the TTC's delay log is one of the richest public datasets on how a transit network actually performs, yet hardly anyone uses it, because it is so messy. I did all of it myself: cleaning the data, geocoding, clustering, running the statistical tests and making every figure.
