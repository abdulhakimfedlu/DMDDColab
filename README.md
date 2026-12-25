# Ethiopian Food Price Spike Prediction

This project uses a Decision Tree classifier to predict whether the price of a staple crop in an Ethiopian market will spike in the following month. It covers maize, teff, wheat and sorghum, using monthly market prices from January 2007 to November 2026.

**Course:** Knowledge Discovery and Data Mining (KDDM), BITS College  
**Team:** Abdulhakim Fedlu (Lead), Fitsum Birhanu, Fikir Samuel, Dagim Bireda, Jabez Shiferaw

## Contents

- [Background and Objective](#background-and-objective)
- [Data Sources](#data-sources)
- [Methodology](#methodology)
- [Results](#results)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)

## Background and Objective

Sudden increases in food prices reduce what households can afford and put food security at risk. A warning one month ahead would give humanitarian organizations, government agencies and traders time to look into a market before the increase happens.

We treat this as a binary classification problem: given the price history of a crop in a market up to the current month, will its price spike next month? A **spike** is a monthly price increase in the top 10% for that crop.

## Data Sources

| Dataset | Role | Description |
|---------|------|-------------|
| [World Bank Real-Time Food Prices (RTFP)](https://microdata.worldbank.org/index.php/catalog/study/ETH_2021_RTFP_v02_M) | Main dataset | Monthly prices by market, 31,070 rows |
| [WFP Food Prices for Ethiopia](https://data.humdata.org/dataset/wfp-food-prices-for-ethiopia) | Validation | Reported market prices, 98 markets after cleaning |
| WFP Markets (same source as above) | Supporting | Market locations and regions |

All three files are included in the repository. See [data/README.md](data/README.md) for details.

## Methodology

The project follows the stages of the Knowledge Discovery in Databases (KDD) process.

### 1. Selection

We kept the market name, region, date and the prices of the four crops from the World Bank dataset.

### 2. Preprocessing

- Removed 239 national "Market Average" rows, leaving 129 markets in 11 regions.
- Corrected the region of one market (Bichena, in Amhara).
- Reshaped the data so that each row is one crop in one market in one month.
- Removed the wheat series of 84 markets where the price more than doubled or fell by more than half in a single month. The most likely cause is a change of unit from 1 kg to 100 kg within the series.

The cleaned dataset has 103,248 rows: 129 markets each for maize, teff and sorghum, and 45 for wheat.

### 3. Integration and Validation

We matched 8,944 World Bank prices with WFP prices for the same crop, market and month. The correlations range from 0.86 (sorghum) to 0.99 (maize), so the two sources broadly agree. About 90% of the matched maize prices are identical in both datasets, so the maize comparison is not fully independent.

### 4. Exploratory Analysis

We studied monthly price changes, a national price index for each crop and volatility by region. Teff is the least volatile crop. Gambela, Benishangul Gumuz and Afar have the most volatile prices, while Amhara and Addis Ababa are the most stable.

![Price volatility by region](outputs/figures/04_region_volatility.png)

### 5. Feature Engineering

The model uses five features, all known before the month being predicted:

| Feature | Meaning |
|---------|---------|
| `pct_change` | Price change this month (%) |
| `avg_change_3m` | Average monthly price change over the last three months |
| `price_vs_12m_avg` | Current price relative to its 12-month average |
| `region_avg_change` | Average price change of the same crop across the region this month |
| `target_month` | Calendar month being predicted, to capture seasonality |

### 6. Modeling

- **Time-based split:** we trained on 2008-2023 (82,944 rows) and tested on 2024-2026 (15,120 rows), so the model is always tested on later data than it learned from.
- **No leakage in the target:** the spike thresholds were calculated from the training years only.
- **Algorithm:** a Decision Tree with a maximum depth of 4, at least 100 samples per leaf and balanced class weights. We chose it because its rules can be read and explained.
- **Warning cutoff:** the model warns when its spike score is about 0.30 or higher, instead of the usual 0.50. We selected this value on 2021-2023 data as the highest cutoff that caught at least 90% of spikes, because a missed spike is more costly than a false alarm.

### 7. Evaluation

We compared the model with its first version, a simple persistence rule and random guessing. Only 5.7% of test rows are spikes, so accuracy is misleading, and we focus on recall, precision and ROC-AUC.

## Results

| Model | Recall | Precision | F1 | Accuracy | Rows flagged |
|-------|--------|-----------|----|----------|--------------|
| **Final Decision Tree** (5 features, cutoff 0.30) | **57.9%** | 6.7% | 0.120 | 51.3% | 49.6% |
| First Decision Tree (3 features, cutoff 0.50) | 37.8% | 8.4% | 0.137 | 72.8% | 25.8% |
| Random guessing (similar number of warnings) | 49.2% | 5.7% | 0.102 | 50.4% | 49.5% |
| Persistence rule (spike now, spike next month) | 10.0% | 10.0% | 0.100 | 89.7% | 5.8% |

- **Overall performance:** the final model catches 57.9% of spikes, about 9 percentage points more than random guessing with a similar number of warnings. Its ROC-AUC is 0.577, where 0.5 is chance.
- **Source of the improvement:** the higher recall comes from the lower cutoff. The two added features raised ROC-AUC only slightly, from 0.559 to 0.577.
- **Main predictors:** the regional average price change (55% of feature importance) and the calendar month (28%).
- **By crop:** recall is highest for sorghum and maize (both 65%), followed by wheat (59%) and teff (38%).

![Feature importance](outputs/figures/06_feature_importance.png)

The model is suitable as a first screening tool that points to markets needing closer attention. It is not a precise forecast. Full results by crop and region are in [outputs/tables/](outputs/tables/).

## Limitations

- **Many false alarms:** about 93% of warnings are not followed by a spike, so they need expert review before any action.
- **Modest predictive power:** the model performs only slightly better than chance.
- **Possible optimism:** we compared several versions on the test years, so the reported recall may be slightly high.
- **Reduced wheat coverage:** 84 of 129 wheat markets were removed because of the unit problem.
- **Price data only:** the model does not include weather, conflict, exchange rates or policy changes.

## Future Work

- Add rainfall, conflict and exchange rate data.
- Test prediction windows of two to three months.
- Train separate models by crop or region.
- Recover the removed wheat series by correcting their units.

## Repository Structure

```
├── data/               # Raw datasets and processed files
├── notebooks/          # Analysis notebooks (see below)
├── outputs/            # Figures and result tables
├── report/             # Written report
├── presentation/       # Presentation material
├── docs/               # Project planning
├── README.md
└── requirements.txt    # Python dependencies
```

| Notebook | Purpose | Author |
|----------|---------|--------|
| [00_final_combined](notebooks/00_final_combined.ipynb) | Complete project in one notebook | Abdulhakim |
| [01_data_selection](notebooks/01_data_selection.ipynb) | Loads the data and selects the required columns | Abdulhakim |
| [02_preprocessing](notebooks/02_preprocessing.ipynb) | Cleans the data and removes faulty price series | Fitsum |
| [03_wfp_integration_validation](notebooks/03_wfp_integration_validation.ipynb) | Compares World Bank prices with WFP prices | Fikir |
| [04_eda](notebooks/04_eda.ipynb) | Explores price changes, trends and regional volatility | Dagim |
| [05_features_target_split](notebooks/05_features_target_split.ipynb) | First version of the features, target and split, later refined in notebook 06 | Jabez |
| [06_decision_tree_model](notebooks/06_decision_tree_model.ipynb) | Trains, improves and tests the Decision Tree | Abdulhakim |
| [07_evaluation_interpretation](notebooks/07_evaluation_interpretation.ipynb) | Interprets the model and its results by crop and region | Fitsum |

## Getting Started

**Requirements:** Python 3.12. The main libraries are pandas, NumPy, scikit-learn and Matplotlib.

1. Clone the repository:

   ```bash
   git clone https://github.com/abdulhakimfedlu/DMDDColab.git
   cd DMDDColab
   ```

2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

   With [uv](https://docs.astral.sh/uv/), use `uv venv --python 3.12` followed by `uv pip install -r requirements.txt` instead.

3. Open `notebooks/00_final_combined.ipynb` in Jupyter or VS Code, select the `.venv` kernel and run all cells.

The combined notebook runs directly from the raw data. To run the individual notebooks instead, run 01 to 07 in order, because some of them use files saved by earlier ones.
