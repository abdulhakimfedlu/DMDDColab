# Ethiopian Food Price Spike Prediction

**Course:** Knowledge Discovery and Data Mining (KDDM), BITS College  
**Team:** Abdulhakim Fedlu (Lead), Fitsum Birhanu, Fikir Samuel, Dagim Bireda, Jabez Shiferaw

## Overview

We developed a machine learning model to predict food price spikes in Ethiopian markets. The project analyzes 20 years of price data (2007-2026) for four staple crops—maize, teff, wheat, and sorghum—across 130 markets to predict whether prices will spike in the next month.

## Why We Built This

Food price volatility is a serious problem for food security in Ethiopia. When prices spike suddenly, vulnerable families can be pushed into poverty and malnutrition within weeks. We wanted to build an early warning system that could help humanitarian organizations, governments, and traders prepare for these spikes before they happen.

Our model catches about 1 in 3 price spikes with one-month advance warning, which is nearly 4 times better than a simple baseline approach. While it generates false alarms (low precision), it works well as a screening tool to flag markets that need closer attention.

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
│   ├── 00_final_combined.ipynb     # Main analysis notebook
│   └── 01 to 07                    # One notebook per project stage
├── outputs/
│   ├── figures/                    # Visualizations
│   ├── tables/                     # Results by crop and region
│   └── *.csv                       # Results tables
├── report/                         # Report sections
├── docs/                           # Documentation
├── .gitignore
├── CONTRIBUTING.md                 # Git steps for the team
├── README.md
└── requirements.txt
```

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

## What We Did

### Data Preparation
We started with the World Bank RTFP dataset (31,070 rows, 130 markets, 2007-2026). During cleaning, we found a significant data quality issue: 84 wheat markets had impossible price jumps (the price doubled or halved in one month) most likely caused by the unit switching from "per kg" to "per 100 kg". The switch happened at different times in different markets, mostly between 2012 and 2020. We had to remove these markets entirely. After cleaning, we had 103,248 rows: 129 markets for maize, teff, and sorghum, but only 45 for wheat.

We validated our data by comparing it with the WFP dataset. The correlations were strong (0.86-0.99), confirming the RTFP data is reliable.

### Features
We created three features based on recent price history:
- This month's price change (%)
- Average change over the last 3 months (momentum)
- Current price vs. 12-month average (is the market "expensive" right now?)

We defined a "spike" as a price increase in the top 10% for each crop. The threshold was calculated only on training data (2008-2023) to avoid leakage.

### Model
We trained a Decision Tree (depth=4, balanced weights) on 2008-2023 data and tested on 2024-2026. We used a time-based split because this is a forecasting problem—we can't train on future data.

For comparison, we built a simple baseline: "if this month is a spike, next month will be too."

## Results

Our Decision Tree catches **37.8% of real spikes** (about 1 in 3), which is nearly 4× better than the baseline (10%). However, precision is low (8.4%)—most predictions are false alarms. This makes sense for an early warning system: it's better to investigate a false alarm than miss a real spike.

### Model Performance

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| Decision Tree | 72.8% | 8.4% | **37.8%** | 0.137 |
| Baseline | 89.7% | 10.0% | 10.0% | 0.100 |

### What Drives Spikes?

The 3-month average price change is the strongest predictor (68% feature importance). This confirms that spikes build gradually—momentum matters more than sudden shocks.

### By Commodity

- **Sorghum** and **maize** are easier to predict (51% and 45% recall)
- **Wheat** is moderate (34% recall)
- **Teff** is hard to predict (12% recall) because it's less volatile

### By Region

Remote border regions (Afar, Gambela, Benishangul Gumuz) have the most volatile prices. Amhara and Addis Ababa are the most stable.

## Limitations

- **Low precision:** 92% of predictions are false alarms. The model needs to be used alongside expert judgment.
- **Missing wheat markets:** We lost 65% of wheat markets due to the data quality issue.
- **Only price data:** The model doesn't know about droughts, conflicts, or policy changes—it only sees price history.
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
