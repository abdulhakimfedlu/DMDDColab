# 3. Exploratory Data Analysis and Data Preparation

## 3.1 Data Selection

This project uses monthly staple food price data from the World Bank's Real-Time Food Prices (RTFP) dataset (`ETH_RTFP_mkt_2007_2026-11-17.csv`), covering **31,070 rows and 74 columns** across **130 Ethiopian markets** from **January 2007 to November 2026**. We selected four core staple crops for analysis: **maize, teff (`teff_fao`), wheat, and sorghum**.

To validate the reliability of the World Bank dataset, we also integrated an external dataset from the World Food Programme (WFP) (`wfp_food_prices_eth.csv` and `wfp_markets_eth.csv`).

---

## 3.2 Data Preprocessing and Cleaning

Before analysis and modeling, we performed the following preprocessing steps on the RTFP dataset:

1. **Column Selection:** Retained only the seven relevant columns (`mkt_name`, `region`, `price_date`, and the four crop price columns).
2. **Region Correction:** Fixed a data-entry error where `Bichena` market had its own name listed in the region column instead of `Amhara`.
3. **Aggregate Removal:** Removed **239 rows** labelled `Market Average` because they represent national aggregates rather than individual market observations.
4. **Completeness Check:** Verified that there were **0 missing values** and **0 duplicate market-month rows** across all selected columns.
5. **Reshaping to Long Format:** Transformed the dataset from wide format (one column per crop) to long format (one row per market, commodity, and month), resulting in **123,324 rows**.

### Detecting and Removing Broken Price Series

During quality inspection, we calculated the month-to-month price ratio for every market-commodity series and flagged any observation where the price doubled (`ratio > 2`) or halved (`ratio < 0.5`) in a single month.

* **Finding:** **84 wheat market series** contained impossible jumps (in 16 of these markets, a rise of more than 1,000% in a single month). The most likely cause is a measurement unit change from **ETB per kilogram** to **ETB per 100 kilograms**. It happened at different times in different markets, mostly between 2012 and 2020 (see `outputs/figures/01_wheat_unit_problem.png`).
* **Action:** Removed all 84 corrupted wheat series to prevent false spike signals from distorting the EDA and Decision Tree model.
* **Result:** **103,248 clean rows** remained, covering **129 markets** each for maize, sorghum, and teff, and **45 clean markets** for wheat.

**Note on Completeness:** The RTFP dataset reports zero missing values because the World Bank statistically imputes gaps in hard-to-reach markets using historical trends and WFP/FAO inputs. Removing the 84 corrupted wheat series (20,076 rows) ensures our analysis reflects genuine price movements across the remaining 432 clean market-commodity series.

---

## 3.3 External Data Integration and Validation

To verify that the cleaned RTFP prices reflect real market conditions, we cross-checked them against WFP retail prices:

* Filtered WFP data to retail prices for white varieties of maize, teff, wheat, and sorghum.
* Standardized all WFP prices to **ETB per 100 KG** and aligned dates to month-start, yielding **10,939 WFP rows across 98 markets**.
* Converted RTFP sorghum prices to per-100-KG for a direct comparison and merged both datasets on market, commodity, and month.

This produced **8,944 matched market-month observations** with strong agreement across all four crops (see `outputs/figures/02_rtfp_vs_wfp.png`):

| Commodity | Matched Observations | Correlation ($r$) | Typical Median Gap |
| :--- | :---: | :---: | :---: |
| **Maize** | 6,153 | 0.99 | 0.0% |
| **Wheat** | 443 | 0.95 | 9.7% |
| **Teff (`teff_fao`)** | 706 | 0.89 | 15.1% |
| **Sorghum** | 1,642 | 0.86 | 16.1% |

Correlations between **0.86 and 0.99** confirm that the World Bank RTFP dataset is reliable for modeling.

The 15.1% median gap for **teff** is expected because WFP retail records were filtered to white teff, whereas the RTFP `teff_fao` series tracks mixed teff varieties, which typically trade at lower prices. Overall, correlations between 0.86 and 0.99 confirm strong consistency between both sources.

---

## 3.4 Exploratory Data Analysis (EDA)

### Monthly Price Changes and National Price Index

Using the **median** monthly percentage change across markets rather than the mean prevents isolated outlier markets from distorting the national trend, while indexing to `Jan 2007 = 100` allows fair comparison across crops recorded in different raw units.

We computed monthly percentage price changes (`pct_change`) for each market-commodity series:

| Commodity | Mean (%) | Std. Dev. (%) | Min (%) | Max (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Maize** | 2.01 | 9.08 | -48.57 | 75.52 |
| **Wheat** | 2.02 | 8.91 | -48.64 | 95.94 |
| **Sorghum** | 1.96 | 7.76 | -41.74 | 64.71 |
| **Teff (`teff_fao`)** | 1.52 | 4.56 | -23.60 | 34.53 |

* **Key Insight:** While average monthly inflation sits around **1.5%–2.0%**, high standard deviations (**7.8%–9.1%** for maize, wheat, and sorghum) show that sharp monthly swings are common. Teff is notably more stable (**4.56%** std. dev.).
* **National Price Index:** Compounding the median monthly price change across markets (base `Jan 2007 = 100`, see `outputs/figures/03_national_price_index.png`) reveals sustained long-term price growth across all four crops, with sharp surges aligning with major shocks: the **2008 global food crisis**, the **2011 Horn of Africa drought**, and the **2020–2022 COVID-19 and conflict period**.

### Regional Price Volatility

| Region | Maize (%) | Sorghum (%) | Teff (%) | Wheat (%) | Average (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Gambela** | 9.3 | 6.7 | 4.6 | 17.5 | **9.5** |
| **B. Gumuz** | 7.7 | 6.9 | 4.2 | 14.7 | **8.4** |
| **Afar** | 8.8 | 8.2 | 4.5 | 11.7 | **8.3** |
| **Dire Dawa** | 11.1 | 9.2 | 4.6 | NaN | **8.3** |
| **Tigray** | 9.9 | 8.2 | 4.5 | 10.3 | **8.2** |
| **Somali** | 9.3 | 9.2 | 5.2 | NaN | **7.9** |
| **Oromia** | 9.0 | 7.8 | 4.5 | 8.6 | **7.5** |
| **SNNPR** | 9.9 | 8.2 | 4.7 | 6.6 | **7.4** |
| **Harari** | 10.7 | 7.2 | 4.0 | NaN | **7.3** |
| **Addis Ababa** | 8.7 | 6.7 | 5.0 | 6.2 | **6.6** |
| **Amhara** | 8.0 | 6.6 | 4.4 | 7.0 | **6.5** |

*Note: Dire Dawa, Somali, and Harari show `NaN` for wheat because all corrupted wheat series in those regions were removed during Step 6; their regional averages are computed across the remaining three crops.*

We measured regional volatility as the standard deviation of monthly percentage price changes per region and commodity (see `outputs/figures/04_region_volatility.png`):

* **Most Volatile Regions:** **Gambela (9.5%)**, **Benishangul Gumuz (8.4%)**, **Afar (8.3%)**, **Dire Dawa (8.3%)**, and **Tigray (8.2%)**. Remote and border regions experience higher instability due to transport costs, conflict, and weaker market integration.
* **Most Stable Regions:** **Amhara (6.5%)** and **Addis Ababa (6.6%)**, reflecting stronger supply-chain connectivity and larger urban/production hubs.

---

## 3.5 Feature Engineering and Train-Test Preparation

| Feature / Variable | Role | Purpose |
| :--- | :--- | :--- |
| `pct_change` | Input Feature | Captures immediate 1-month price momentum |
| `avg_change_3m` | Input Feature | Captures 3-month rolling trend (strongest predictor) |
| `price_vs_12m_avg` | Input Feature | Measures current price relative to its 12-month average |
| `spike_next` | Target (`0`/`1`) | Flags whether next month's increase exceeds the training top-10% threshold |

To prepare the cleaned dataset for the Decision Tree classifier, we engineered three momentum and relative-price features per market-commodity series:

1. **`pct_change`:** Current month's percentage price change (short-term momentum).
2. **`avg_change_3m`:** Rolling 3-month average percentage change (recent trend).
3. **`price_vs_12m_avg`:** Current price divided by its 12-month rolling average (relative price level).

Two more features, the regional average change and the calendar month, were added later to improve the tree. They are described in Section 4.4.

### Target Definition and Time-Based Split

* **Time-Based Split:** To prevent data leakage in time-series forecasting, we split strictly by time rather than randomly—training on **2008–2023 (82,944 rows)** and testing on **2024–2026 (15,120 rows)**.
* **Spike Thresholds:** A price spike (`spike_next = 1`) is defined as a next-month price increase in the **top 10%** of the training period only: **13.25% (maize)**, **11.34% (wheat)**, **11.19% (sorghum)**, and **7.01% (teff)**. Spikes make up **10.0%** of the training set and **5.7%** of the more stable 2024–2026 test set.

Dropping the initial 11-month rolling window and the final month without a next-month label removes **5,184 rows**, leaving **98,064 modeling rows** (**82,944** for training and **15,120** for testing). This prepared dataset feeds directly into the Decision Tree classifier evaluated in Section 4.
