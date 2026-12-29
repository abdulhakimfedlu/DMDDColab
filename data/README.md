# Data

This folder holds the raw data we will use for the project. I did not change any of these files. All the cleaning happens in the notebooks, and the cleaned versions are saved in the `processed` folder.

## Files

**1. ETH_RTFP_mkt_2007_2026-11-17.csv** (main dataset)
This is the Ethiopia Real-Time Food Prices file from the World Bank. It has one row per market per month, from January 2007 to November 2026. It has 31,070 rows, 130 markets and 74 columns. I only use the market name, the region, the date and the prices of maize, teff, wheat and sorghum (the columns that start with `c_`). I got it from the World Bank Microdata Library: https://microdata.worldbank.org/index.php/catalog/study/ETH_2021_RTFP_v02_M
To download it I opened the "Get Microdata" tab and signed in with a free World Bank account. The file is updated from time to time, so a newer one may have a different date in its name.

**2. wfp_food_prices_eth.csv** (supporting dataset)
This is the Ethiopia food price file from the World Food Programme (WFP). Each row is one price for one commodity in one market in one month, with the unit and whether it is a retail or wholesale price. I use it to check the World Bank prices against prices reported directly from the markets. I got it from the Humanitarian Data Exchange: https://data.humdata.org/dataset/wfp-food-prices-for-ethiopia

**3. wfp_markets_eth.csv** (supporting dataset)
This is the list of WFP markets with their region, zone and coordinates. I use it to add the region name to the WFP prices. It is on the same Humanitarian Data Exchange page as the file above.

## The processed folder

`processed/` holds the files that each notebook saves for the next one. They are made by running the notebooks in order (01 to 07), so I do not edit them by hand.

- `01_rtfp_selected.csv`: the selected columns (notebook 01)
- `02_rtfp_long_clean.csv`: the cleaned prices, one row per market, crop and month (notebook 02)
- `05_train.csv` and `05_test.csv`: the features and the spike label for the training and test years (notebook 05)

## Note

The file names must stay exactly as they are, because the notebooks load them by name. If a file is missing or has a different name, the notebooks will stop with a FileNotFoundError.
