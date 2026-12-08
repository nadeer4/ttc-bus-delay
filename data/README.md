# Data

| Folder | Contents | Source |
|---|---|---|
| `raw/` | Original TTC delay logs (not included) | [TTC Bus Delay Data](https://open.toronto.ca/dataset/ttc-bus-delay-data/) |
| `processed/` | `ttc_bus_delays_2014_2025_clean.csv.gz`: 768,187 cleaned incidents, built by notebook 01; incident lookup tables | Built in this project |
| `reference/centreline-intersection-4326.csv` | Coordinates of every City of Toronto intersection | [Intersection File](https://open.toronto.ca/dataset/intersection-file-city-of-toronto/) |
| `reference/ttc_stops.txt` | TTC stop names and coordinates (GTFS `stops.txt`) | [TTC Routes and Schedules](https://open.toronto.ca/dataset/ttc-routes-and-schedules/) |
| `reference/osm_lookups.csv` | Cached OpenStreetMap coordinates for 87 locations not in the files above (looked up 2026-11-17) | © OpenStreetMap contributors |

## Rebuilding the cleaned data

1. Open the [TTC Bus Delay Data](https://open.toronto.ca/dataset/ttc-bus-delay-data/) page.
2. Download these 12 files into `data/raw/`:
   - `ttc-bus-delay-data-2014.xlsx` … `ttc-bus-delay-data-2024.xlsx`
   - `TTC_Bus_Delay_Data_since_2025.csv`
3. Run `notebooks/01_data_cleaning.ipynb`. If a file is missing, the notebook says which one, and it checks that the result has 768,187 rows.

The 2025+ file keeps growing. Rows from 2026 onward are excluded, so later downloads give the same 2014–2025 table, unless the TTC revises past records.

City of Toronto data: [Open Government Licence – Toronto](https://open.toronto.ca/open-data-licence/).
