# US AI electricity demand and county-level impacts

This repository reproduces Figures 1–5 and the Figure 4 sensitivity analysis from processed U.S. county and state data for 2025, 2030 and 2035. It covers electricity demand, generation, prices, freshwater consumption, renewable land occupation, emissions and source-attributed health impacts. The workflow begins with the supplied tables. Upstream model runs are outside its scope.

1. **Code** contains five Jupyter notebooks and the Python package list.
2. **Data** contains the input tables, county boundaries and a reference copy of each figure source workbook.

## Requirements

The notebooks were tested with Python 3.12.16 on Linux. The main packages are NumPy 2.3.5, pandas 2.2.3, Matplotlib 3.10.8, GeoPandas 1.2.1, openpyxl 3.1.5 and XlsxWriter 3.3.5. The tested package versions are listed in `Code/requirements.txt`.

Use a Python 3.12 environment with JupyterLab or another Jupyter interface. From the folder containing both extracted directories, run

```bash
python -m pip install -r Code/requirements.txt
python -m pip install jupyterlab
python -m jupyter lab
```

All inputs are local. The detailed county maps produce large vector files. Allow at least 2 GB of free disk space for outputs and run one notebook at a time to limit memory use. The figures request Arial. Fallback fonts may change text placement across systems.

## Codes

| Notebook | Calculation and output |
| --- | --- |
| `USAI_01_electricity_demand_generation_prices.ipynb` | Sums county AI capacity and electricity use, maps generation and marginal price changes, and plots state retail rate changes. |
| `USAI_02_water_consumption.ipynb` | Calculates monthly on-site consumption, adds changes in power sector consumption and derives monthly per-capita and seasonal values. |
| `USAI_03_wind_solar_land_occupation.ipynb` | Calculates changes in onshore wind and utility-scale solar photovoltaic (PV) area, concentration curves and shares of available area. |
| `USAI_04_emissions_health_damages.ipynb` | Calculates changes in NOₓ and SO₂ emissions, monetary damage and mortality. The sensitivity panels compare damage totals, county ranks and overlap among the highest-damage counties. |
| `USAI_05_geographic_distribution.ipynb` | Combines the first four source workbooks to compare state shares of national AI capacity with shares of changes in electricity generation, water, land, emissions and health damages. |

## Data

The two-digit number after `USAI_` identifies the figure. Read county FIPS codes as five-character strings, including leading zeros. Low, Mid and High identify the three AI cases. A change is the case value minus the baseline for the same year. Signed totals retain increases and decreases.

### Figure 1

| File | Contents |
| --- | --- |
| `USAI_01_state_ai_capacity_shares.csv` | State fractions of national AI capacity. |
| `USAI_01_county_ai_capacity_gw.csv` | County AI capacity in GW. |
| `USAI_01_county_ai_electricity_mwh.csv` | Annual county AI electricity use in MWh. |
| `USAI_01_county_generation_mwh.csv` | Baseline electricity generation and its change in the 2035 High case, in MWh. |
| `USAI_01_county_marginal_price_change.csv` | County marginal electricity price changes in US dollars per MWh. |
| `USAI_01_state_retail_rate_change.csv` | State retail rate changes in 2022 US dollars per MWh. |

### Figure 2

| File | Contents |
| --- | --- |
| `USAI_02_county_ai_it_load_mw.csv` | Average county AI IT load in MW by year and case. |
| `USAI_02_county_monthly_wue.csv` | Monthly water usage effectiveness in liters per kWh of IT electricity. |
| `USAI_02_county_population.csv` | County population in persons, aligned to the county identifiers used for the water calculation. |
| `USAI_02_monthly_power_sector_consumption_m3.csv` | Monthly power sector consumption in m³ by state, county and case, including the baseline. |
| `USAI_02_power_plant_county_crosswalk.csv` | Weights linking state and county names in the power sector table to county FIPS codes. |

Monthly on-site consumption in m³ equals IT load in MW multiplied by calendar hours and monthly WUE in L/kWh. The state bars and seasonal distributions use the 2035 High case. The seasonal panel covers the 24 states with the highest population-weighted monthly changes per person.

### Figures 3 and 4

- `USAI_03_county_wind_solar_area_km2.csv` contains occupied and available land area in km² by technology. When both the case and baseline lack a built area, the change is zero. A missing or nonpositive available area leaves the percentage undefined.
- `USAI_04_county_emissions_and_health.csv` contains annual NOₓ and SO₂ emissions in tonnes, annual damage in 2004 US dollars and annual mortality in lives. The notebook converts damage to 2022 US dollars using the CPI-U ratio 292.655 / 188.9. The input has one blank SO₂ value for FIPS 51199 in the 2035 High case. The calculation treats it as zero.

In Figure 3, a numerical discrepancy between datasets gives a wind area change of 111.11% of available wind area for FIPS 51810 in the 2030 and 2035 High cases. Only the map display is capped at 100%. The `maps_high_case` sheet keeps both values and flags these two rows. The cap does not affect area totals or Figure 5.

### County boundaries

Keep both boundary archives zipped inside `Data`. Figures 1 and 2 read `USAI_county_boundaries_2022.zip` from the supplied ReEDS county layer. Figures 3 and 4 read `USAI_county_boundaries_2024.zip` from the [U.S. Census Bureau 2024 cartographic boundary files](https://www2.census.gov/geo/tiger/GENZ2024/shp/cb_2024_us_county_20m.zip). Both layers use county FIPS codes for joins.

## Running the code

1. Extract `Code.zip` and `Data.zip` into the same project folder. Check that `Code` and `Data` are directly inside that folder.
2. Open a notebook and check `ROOT` in its first code cell. The default works when the working directory is the project folder or its `Code` subfolder. For any other location, replace the assignment with your own download path, for example `ROOT = Path(r"D:/Projects/USAI")`.
3. Run notebooks 01–04 from top to bottom, starting each with a fresh kernel. They can run in any order. The notebooks create `Outputs` beside `Code` and `Data`. Open the saved graphics there.
4. Run notebook 05 after the first four source workbooks have been written. It reads the newly generated workbooks in `Outputs`. To run only notebook 05, copy the four main source workbooks for Figures 1–4 from `Data/SourceData` into `Outputs` first.

### Checking the results

A complete run produces 15 PNG files, 14 PDF files, 3 SVG files and 6 Excel workbooks. Figures 1 and 2 are saved as separate panels. Figure 4 has a separate sensitivity figure and workbook. Figure 5 is saved as a PNG and a workbook.

Compare the sheets in `Outputs/*_source.xlsx` with their namesakes in `Data/SourceData`. These reference workbooks contain plotted data and fields used by Figure 5. Compare values by sheet and column, since workbook timestamps can differ.

In Figure 5, the share for a group of states equals its total divided by the corresponding national total. Positive-only shares exclude negative state changes from both totals. For a positive threshold, the group includes states with AI capacity shares strictly below it. At zero, the group includes states with zero AI capacity. The baseline land growth comparison uses the change from 2025 to 2035.

## Citation

Please use the following citation when using the data, methods or results of this work:

Xiao, T., You, F., SRedistribution of Economic, Environmental and Public-Health Impacts under Power-System Adaptation to AI Data Center Growth. Submitted to Nature Sustainability.
