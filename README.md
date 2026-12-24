# Ethiopian Food Price Spike Prediction

**Course:** Knowledge Discovery and Data Mining (KDDM), BITS College  
**Team:** Abdulhakim Fedlu (Lead), Fitsum Birhanu, Fikir Samuel, Dagim Bireda, Jabez Shiferaw

## Overview

We developed a machine learning model to predict food price spikes in Ethiopian markets. The project analyzes 20 years of price data (2007-2026) for four staple crops—maize, teff, wheat, and sorghum—across 130 markets to predict whether prices will spike in the next month.

## Why We Built This

Food price volatility is a serious problem for food security in Ethiopia. When prices spike suddenly, vulnerable families can be pushed into poverty and malnutrition within weeks. We wanted to build an early warning system that could help humanitarian organizations, governments, and traders prepare for these spikes before they happen.

Our model catches about 58% of price spikes with one-month advance warning. To do this it warns in about half of all months, and most warnings are false alarms, so it is a first screening tool to flag markets that need closer attention, not a precise forecast.

## Data

We used three publicly available datasets:

**1. World Bank Real-Time Food Prices (RTFP) - Ethiopia**  
Our main dataset with monthly prices for four crops across 130 markets from 2007 to 2026 (31,070 observations). Download from [World Bank Microdata Library](https://microdata.worldbank.org/index.php/catalog/study/ETH_2021_RTFP_v02_M).

**2. WFP Food Prices for Ethiopia**  
World Food Programme price data from 98 markets (after cleaning). We used this to validate the accuracy of the RTFP dataset. Download from [Humanitarian Data Exchange](https://data.humdata.org/dataset/wfp-food-prices-for-ethiopia).

**3. WFP Markets Metadata**  
Market locations and regions, used to add geographic information to the WFP data. Same source as above.

**Note:** The CSV files are included in the `data/` folder, so you don't need to download them. The links above show where they came from. See [data/README.md](data/README.md) for details.

## Project Structure

```
├── data/                           # Raw CSV files and processed data
├── notebooks/
│   ├── 00_final_combined.ipynb     # Main notebook, joins 01 to 07
│   └── 01 to 07                    # One notebook per project stage
├── outputs/
│   ├── figures/                    # Visualizations
│   ├── tables/                     # Results by crop and region
│   └── *.csv                       # Results tables
├── report/                         # Report sections
├── presentation/                   # Presentation files
├── docs/                           # Team plan
├── .gitignore
├── CONTRIBUTING.md                 # Git steps for the team
├── README.md
└── requirements.txt                # Python packages
```

### Notebooks

| Notebook | What it does | Author |
|----------|--------------|--------|
| `00_final_combined` | The full project in one notebook | Abdulhakim |
| `01_data_selection` | Loads the World Bank data and keeps the columns we need | Abdulhakim |
| `02_preprocessing` | Cleans the data and removes broken price series | Fitsum |
| `03_wfp_integration_validation` | Checks our prices against the WFP data | Fikir |
| `04_eda` | Explores price changes, the national index and regional volatility | Dagim |
| `05_features_target_split` | First version of the features, spike target and time split | Jabez |
| `06_decision_tree_model` | Trains, improves and tests the Decision Tree | Abdulhakim |
| `07_evaluation_interpretation` | Explains the tree and the results by crop and region | Fitsum |

## How to Run

**Prerequisites:** Python 3.12 and, if you want the faster setup, [uv](https://docs.astral.sh/uv/)

1. Clone this repository. The CSV files are already in the `data/` folder.
2. Create the environment and install the packages, using **one** of these options.

   **Option A: uv (faster).** Install uv once with `winget install astral-sh.uv` on Windows, or see the [install guide](https://docs.astral.sh/uv/getting-started/installation/) for other systems. Then run:
   ```bash
   uv venv --python 3.12
   uv pip install -r requirements.txt
   ```

   **Option B: pip.**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Open `notebooks/00_final_combined.ipynb` in VS Code or Jupyter, choose `.venv` as the kernel, and run all cells

The final notebook runs on its own from the raw files. To run the separate notebooks instead, run 01 to 07 in order, because some of them use files saved by earlier ones.

Team members: see [CONTRIBUTING.md](CONTRIBUTING.md) for our Git steps.

## What We Did

### Data Preparation
We started with the World Bank RTFP dataset (31,070 rows, 130 markets, 2007-2026). During cleaning, we found a significant data quality issue: 84 wheat markets had impossible price jumps (the price doubled or halved in one month) most likely caused by the unit switching from "per kg" to "per 100 kg". The switch happened at different times in different markets, mostly between 2012 and 2020. We had to remove these markets entirely. After cleaning, we had 103,248 rows: 129 markets for maize, teff, and sorghum, but only 45 for wheat.

We validated our data by comparing it with the WFP dataset. The correlations were strong (0.86-0.99), so the two sources agree well. For maize this is not a fully independent check, because about 90% of the prices are identical in both datasets.

![World Bank and WFP prices compared](outputs/figures/02_rtfp_vs_wfp.png)

### Features
We created five features from the price data:
- This month's price change (%)
- Average change over the last 3 months (momentum)
- Current price vs. 12-month average (is the market "expensive" right now?)
- Average change of the same crop across the region this month
- Calendar month being predicted (harvest season)

We defined a "spike" as a price increase in the top 10% for each crop. The threshold was calculated only on training data (2008-2023) to avoid leakage.

### Model
We trained a Decision Tree (depth=4, balanced weights) on 2008-2023 data and tested on 2024-2026. We used a time-based split because this is a forecasting problem—we can't train on future data.

The tree warns when its spike score is 0.30 or higher, instead of the usual 0.50. We chose this cutoff on 2021-2023 data: it is the highest one that still catches at least 90% of spikes there.

For comparison, we used simple methods such as random guessing and the rule "if this month is a spike, next month will be too."

### How We Improved the Model
Our first tree used only the first three features and the normal cutoff. We kept the same algorithm and tree settings and made two changes:

| Step | Recall | Precision | Months flagged |
|------|--------|-----------|----------------|
| First version: 3 features, cutoff 0.50 | 37.8% | 8.4% | 25.8% |
| Add the regional average and the calendar month | 37.4% | 7.9% | 27.0% |
| Lower the cutoff to 0.30 | **57.9%** | 6.7% | 49.6% |

The new features alone did not raise recall. The gain comes from the lower cutoff, which means more warnings. We accepted more false alarms because, for an early warning system, missing a real spike is worse.

## Results

On the test years (15,120 rows, of which 866 are real spikes), our Decision Tree catches **57.9% of real spikes**. It warns in 49.6% of months, and random guessing with that many warnings would catch about 49%, so the model is about 9 points better than chance. Precision is low (6.7%), so most warnings are false alarms.

### Model Performance

| Model | Accuracy | Precision | Recall | F1 | Months flagged |
|-------|----------|-----------|--------|----|----------------|
| Decision Tree (5 features, cutoff 0.30) | 51.3% | 6.7% | **57.9%** | 0.120 | 49.6% |
| First version (3 features, cutoff 0.50) | 72.8% | 8.4% | 37.8% | 0.137 | 25.8% |
| Random guessing (same number of warnings) | 50.4% | 5.7% | 49.2% | 0.102 | 49.5% |
| Baseline (spike now, spike next) | 89.7% | 10.0% | 10.0% | 0.100 | 5.8% |

ROC-AUC, which does not depend on the cutoff, is 0.577 (first version: 0.559, chance: 0.5). We compared several versions on the test years before choosing this one, so the recall may be slightly optimistic.

### What Drives Spikes?

The average price change across the region is the strongest predictor (55% feature importance), followed by the calendar month (28%). Spikes tend to follow regional price rises and the season.

![Feature importance](outputs/figures/06_feature_importance.png)

### By Commodity

- **Sorghum** and **maize** are easier to predict (both 65% recall)
- **Wheat** is moderate (59% recall)
- **Teff** is the hardest to predict (38% recall) because it's less volatile

### By Region

Remote border regions (Afar, Gambela, Benishangul Gumuz) have the most volatile prices. Amhara and Addis Ababa are the most stable.

Among regions with at least 20 real spikes, the model works best in SNNPR (68% recall) and Tigray (67%), and worst in Somali (45%). Benishangul Gumuz, Addis Ababa, Dire Dawa and Harari have fewer than 20 real spikes in the test years, so their results are not reliable.

![Price volatility by region](outputs/figures/04_region_volatility.png)

## Limitations

- **Low precision:** About 93% of warnings are false alarms. The model needs to be used alongside expert judgment.
- **Only a little better than chance:** ROC-AUC is 0.577, where 0.5 is chance.
- **Missing wheat markets:** We lost 65% of wheat markets due to the data quality issue.
- **Only price data:** The model doesn't know about droughts, conflicts, or policy changes—it only sees price history.
- **Notebook 05 is an earlier version:** It uses a fixed 10% spike line and an 80/20 split. The final model uses the features, target and split in notebook 06.
- **Short-term:** One-month lead time is good for rapid response but not long-term planning.

## What We'd Do Next

If we continued this project, we'd:
- Add rainfall data, conflict events, and exchange rates
- Try longer prediction windows (2-3 months)
- Build separate models for each region or commodity
- Contact the World Bank about fixing the wheat unit issue

## Technologies Used

- **Python 3.12** for all analysis
- **pandas** for data manipulation
- **scikit-learn** for the Decision Tree model
- **matplotlib** for visualizations
- **Jupyter** for the notebook environment
- **uv** (optional) for creating the environment and installing packages

---

**Team:** Abdulhakim Fedlu (Lead), Fitsum Birhanu, Fikir Samuel, Dagim Bireda, Jabez Shiferaw  
**Course:** Knowledge Discovery and Data Mining (KDDM), BITS College
