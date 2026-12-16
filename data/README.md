# Data folder

This folder holds the raw datasets for the project. Please do not edit, rename or delete them. Notebooks only read them.

## Raw files (in this folder)

| File | What it contains | Used for |
| --- | --- | --- |
| `ETH_RTFP_mkt_2007_2026-11-17.csv` | World Bank Real-Time Food Prices for Ethiopia: monthly prices for 130 markets, January 2007 to November 2026 (31,070 rows) | Main dataset: analysis and model |
| `wfp_food_prices_eth.csv` | WFP market prices for Ethiopia: dates, markets, commodities, units, price types, prices | Supporting dataset: checking the World Bank prices |
| `wfp_markets_eth.csv` | WFP market list: market name, region, zone, latitude and longitude | Adds region information to the WFP prices |

## Where to download them

1. **World Bank RTFP file**: https://microdata.worldbank.org/index.php/catalog/study/ETH_2021_RTFP_v02_M
   Open the "Get Microdata" tab (a free World Bank account is needed) and download `ETH_RTFP_mkt_2007_2026-11-17.csv`.
2. **WFP files**: https://data.humdata.org/dataset/wfp-food-prices-for-ethiopia
   Download `wfp_food_prices_eth.csv` and `wfp_markets_eth.csv`.


