# Ethiopian Food Price Spike Prediction

This project predicts, one month ahead, whether the price of a staple crop in an Ethiopian market will spike. We used three algorithms: a Decision Tree first, and then regression and a Random Forest to check if the results improve. The project covers maize, teff, wheat and sorghum in 129 markets, using monthly prices from January 2007 to November 2026.

On unseen data from 2024 to 2026, the Random Forest gave the best results. It catches 65.0% of price spikes, compared with 57.9% for the Decision Tree and 57.3% for logistic regression. We keep the Decision Tree as our main model because every warning it gives can be explained. Even for the Random Forest, only 7.9% of warnings are followed by a spike, so the project is a first screening tool and not a precise forecast.

**Course:** Knowledge Discovery and Data Mining (KDDM), BITS College  
**Team:** Abdulhakim Fedlu (Lead), Fitsum Birhanu, Fikir Samuel, Dagim Bireda, Jabez Shiferaw  
**Full documentation:** [KDDM Full Documentation.pdf](KDDM%20Full%20Documentation.pdf)

## Contents

- [Background](#background)
- [How to Run](#how-to-run)
- [Repository Structure](#repository-structure)
- [Data Sources](#data-sources)
- [Methodology](#methodology)
- [Results](#results)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Documentation and Contributing](#documentation-and-contributing)

## Background

Sudden increases in food prices reduce what households can afford and put food security at risk. A warning one month ahead would give humanitarian organizations, government agencies and traders time to look into a market before the increase happens.

We treat this as a binary classification problem: given the price history of a crop in a market up to the current month, will its price spike next month? A **spike** is a monthly price increase in the top 10% for that crop, measured on the training years.

## How to Run

The project requires Python 3.12 or later. We recommend [uv](https://docs.astral.sh/uv/), which installs the exact package versions recorded in `uv.lock`. The datasets are included in the repository, so no separate download is needed.

### 1. Clone the repository

```bash
git clone https://github.com/abdulhakimfedlu/DMDDColab.git
cd DMDDColab
```

### 2. Install the dependencies

**Option A: uv (recommended).** [Install uv](https://docs.astral.sh/uv/getting-started/installation/) if you do not have it, then run:

```bash
uv sync
```

This creates a `.venv` folder with Python 3.12 and all the dependencies. If you do not have Python 3.12, uv downloads it.

**Option B: pip.** This installs the latest package versions instead of the locked ones.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Run the notebooks

Start Jupyter:

```bash
uv run jupyter lab             # with pip: jupyter lab
```

Open `notebook_decision_tree/decision_tree_final_notebook.ipynb` and run all cells. You can also open it in VS Code and select the `.venv` kernel.

The final notebook runs the whole Decision Tree part from the raw data. To go through it stage by stage, run notebooks 01 to 07 in order. Each one does a single stage and saves a file for the next, so no step is repeated. For the second algorithm, open `notebook_regression/regression_comparison.ipynb`. For the third, open `notebook_random_forest/random_forest_comparison.ipynb`. Both also run on their own from the raw data. The Random Forest notebook takes about two minutes.

## Repository Structure

```text
├── data/                    # Raw datasets and processed files
├── docs/                    # Project planning
├── notebook_decision_tree/  # First algorithm: Decision Tree
├── notebook_regression/     # Second algorithm: regression
├── notebook_random_forest/  # Third algorithm: Random Forest
├── outputs/                 # Figures, result tables and the trained Decision Tree
├── report/                  # Report sections in Markdown
├── .python-version          # Python version used by uv (3.12)
├── CONTRIBUTING.md          # Git workflow for the team
├── KDDM Full Documentation.pdf  # Full project documentation
├── pyproject.toml           # Project details and dependencies
├── requirements.txt         # Dependencies for pip
└── uv.lock                  # Exact dependency versions for uv
```

| Notebook | Purpose | Author |
|----------|---------|--------|
| [decision_tree_final_notebook](notebook_decision_tree/decision_tree_final_notebook.ipynb) | Complete Decision Tree project in one notebook | Abdulhakim |
| [01_data_selection](notebook_decision_tree/01_data_selection.ipynb) | Loads the data and selects the required columns | Abdulhakim |
| [02_preprocessing](notebook_decision_tree/02_preprocessing.ipynb) | Cleans and reshapes the data and removes faulty price series | Fitsum |
| [03_wfp_integration_validation](notebook_decision_tree/03_wfp_integration_validation.ipynb) | Compares World Bank prices with WFP prices | Fikir |
| [04_eda](notebook_decision_tree/04_eda.ipynb) | Explores price changes, trends and regional volatility | Dagim |
| [05_feature_engineering](notebook_decision_tree/05_feature_engineering.ipynb) | Creates the five features and the spike label, and splits the data by time | Jabez |
| [06_decision_tree_model](notebook_decision_tree/06_decision_tree_model.ipynb) | Trains the Decision Tree and chooses the warning cutoff | Abdulhakim |
| [07_evaluation_interpretation](notebook_decision_tree/07_evaluation_interpretation.ipynb) | Tests the tree on unseen years, compares it with simple methods and explains the results by crop and region | Fitsum |
| [regression_comparison](notebook_regression/regression_comparison.ipynb) | Tests logistic and linear regression and compares them with the Decision Tree | Abdulhakim |
| [random_forest_comparison](notebook_random_forest/random_forest_comparison.ipynb) | Tests a Random Forest with more features, checks class imbalance and overfitting, and compares it with the Decision Tree | Abdulhakim |

## Data Sources

| Dataset | Role | Description |
|---------|------|-------------|
| [World Bank Real-Time Food Prices (RTFP)](https://microdata.worldbank.org/index.php/catalog/study/ETH_2021_RTFP_v02_M) | Main dataset | Monthly prices by market, 31,070 rows |
| [WFP Food Prices for Ethiopia](https://data.humdata.org/dataset/wfp-food-prices-for-ethiopia) | Validation | Reported market prices, 98 markets after cleaning |
| WFP Markets (same source as above) | Supporting | Market locations and regions |

See [data/README.md](data/README.md) for details of each file.

## Methodology

The project follows the stages of the Knowledge Discovery in Databases (KDD) process.

1. **Selection.** We kept the market name, region, date and the prices of the four crops from the World Bank dataset.
2. **Preprocessing.** We removed the national average rows, corrected the region of one market and reshaped the data to one row per crop, market and month. We also removed the wheat series of 84 markets with impossible price jumps, most likely caused by a change of unit from 1 kg to 100 kg. The cleaned dataset has 103,248 rows.
3. **Validation.** We matched 8,944 World Bank prices with WFP prices for the same crop, market and month. Correlations range from 0.86 (sorghum) to 0.99 (maize). About 90% of the matched maize prices are identical in both datasets, so the maize comparison is not fully independent.
4. **Exploratory analysis.** Teff is the least volatile crop. Prices are most volatile in Gambela, Benishangul Gumuz and Afar, and most stable in Amhara and Addis Ababa.
5. **Feature engineering.** We built five main features, and 15 more for the Random Forest. All are known before the month being predicted (see below).
6. **Modeling.** We trained a Decision Tree first, then logistic and linear regression as a second algorithm, and a Random Forest as a third. All were trained on 2008-2023 (82,944 rows) and tested on 2024-2026 (15,120 rows).
7. **Evaluation.** We compared the Decision Tree with its first version, a simple persistence rule and random guessing, and then with regression and the Random Forest.

### Features

| Feature | Meaning |
|---------|---------|
| `pct_change` | Price change this month (%) |
| `avg_change_3m` | Average monthly price change over the last three months |
| `price_vs_12m_avg` | Current price relative to its 12-month average |
| `region_avg_change` | Average price change of the same crop across the region this month |
| `target_month` | Calendar month being predicted, to capture seasonality |

The Decision Tree and regression use these five features. The Random Forest also uses 15 new ones and a marker for each crop, 24 in total. The new features describe earlier price changes, how much a price usually jumps, recent highs and lows, the national price change, the price compared with the region, and the other crops in the same market.

### Feature Engineering Details

- Each feature is created separately for a market and crop, so one market's price history does not mix with another.
- `pct_change` compares the current price with the previous month. `avg_change_3m` summarizes the three previous monthly changes.
- `price_vs_12m_avg` shows whether the current price is above or below its rolling 12-month average.
- `region_avg_change` combines current monthly price changes for the same crop across markets in the same region.
- `target_month` stores the month of the next price observation, allowing the model to recognize seasonal patterns.
- The feature calculations use rolling windows and information available through the current month. The target and its result are not used in a feature.
- The training spike thresholds and the final feature table are created in [05_feature_engineering.ipynb](notebook_decision_tree/05_feature_engineering.ipynb).

### Model Design

- **First algorithm:** a Decision Tree with a maximum depth of 4, at least 100 samples per leaf and balanced class weights. We chose it because its rules can be read and explained.
- **Second algorithm:** regression. Logistic regression (balanced class weights) predicts whether a spike will follow. Linear regression predicts the size of the price change, and it warns when that is above the spike threshold of the crop.
- **Third algorithm:** a Random Forest of 300 trees that vote together, with a maximum depth of 6, at least 100 samples per leaf and balanced class weights.
- **Class imbalance:** only 10% of training rows are spikes, so we use balanced class weights and a lower warning cutoff, and we do not rely on accuracy.
- **Overfitting:** we limit the depth and leaf size of the tree and the forest. The forest settings were chosen on the training years only.
- **Leakage control:** the test period is always later than the training period, and the spike thresholds were calculated from the training years only.
- **Warning cutoff:** the Decision Tree warns when its spike score is about 0.30 or higher, instead of the usual 0.50. We selected this value on 2021-2023 data as the highest cutoff that caught at least 90% of spikes, because a missed spike is more costly than a false alarm. The cutoffs of logistic regression (0.39) and the Random Forest (0.36) were selected in the same way.

## Results

Only 5.7% of test rows are spikes, so accuracy is misleading. A model that never warns would score about 94%. We therefore focus on recall (the share of spikes caught) and precision (the share of warnings that were correct).

### First algorithm: Decision Tree

| Model | Recall | Precision | F1 | Accuracy | Rows flagged |
|-------|--------|-----------|----|----------|--------------|
| **Final Decision Tree** (5 features, cutoff 0.30) | **57.9%** | 6.7% | 0.120 | 51.3% | 49.6% |
| First Decision Tree (3 features, cutoff 0.50) | 37.8% | 8.4% | 0.137 | 72.8% | 25.8% |
| Random guessing (similar number of warnings) | 49.2% | 5.7% | 0.102 | 50.4% | 49.5% |
| Persistence rule (spike now, spike next month) | 10.0% | 10.0% | 0.100 | 89.7% | 5.8% |

- **Source of the improvement:** the higher recall comes mainly from the lower cutoff, which also flags about half of all rows. The two added features raised ROC-AUC only slightly, from 0.559 to 0.577.
- **Main predictors:** the regional average price change (55% of feature importance) and the calendar month (28%).
- **By crop:** recall is highest for sorghum and maize (both 65%), followed by wheat (59%) and teff (38%).

### Second algorithm: regression

We used regression to check if a different algorithm improves the results. It did not.

| Algorithm | Spikes caught (of 866) | Recall | Precision | False alarms | Rows flagged | ROC-AUC |
|-----------|------------------------|--------|-----------|--------------|--------------|---------|
| **Decision Tree** | 501 | **57.9%** | 6.7% | 6,995 | 49.6% | 0.577 |
| Logistic regression | 496 | 57.3% | 6.2% | 7,546 | 53.2% | 0.548 |
| Linear regression | 1 | 0.1% | 10.0% | 9 | 0.1% | 0.514 |

- **Logistic regression** is close to the Decision Tree, but it catches slightly fewer spikes and gives more false alarms.
- **Linear regression** does not suit this problem. It almost always predicts a small change, so it almost never warns.

### Third algorithm: Random Forest

We used a Random Forest to check if a stronger model improves the results. It did on every overall measure, but not for teff.

| Algorithm | Spikes caught (of 866) | Recall | Precision | False alarms | Rows flagged | ROC-AUC |
|-----------|------------------------|--------|-----------|--------------|--------------|---------|
| Decision Tree (5 features) | 501 | 57.9% | 6.7% | 6,995 | 49.6% | 0.577 |
| **Random Forest** (24 features) | 563 | **65.0%** | 7.9% | 6,527 | 46.9% | 0.623 |

- **Source of the improvement:** both the algorithm and the new features help. With the same five features, the Random Forest reaches a ROC-AUC of 0.598. With all 24 features, the Decision Tree reaches 0.608.
- **Main predictors:** the national price change of the crop and the calendar month.
- **By crop:** recall rises to 80% for sorghum, 72% for maize and 67% for wheat, but for teff it falls from 38% to 34%.
- **Our choice:** the Random Forest is the most accurate, but we keep the Decision Tree as the main model. It asks at most four questions, so each warning can be explained, while the forest combines 300 trees.

### Class imbalance and overfitting

- **Class imbalance:** we compared four methods on training years the models had not seen. Balanced class weights raised the ROC-AUC of the Decision Tree from 0.592 to 0.633, and that of the Random Forest from 0.690 to 0.703. Removing calm rows or repeating spike rows was not clearly better, so we kept the class weights.
- **Overfitting:** our first Random Forest had no depth limit and memorised too much. The simpler one has a smaller gap between training and test scores.

| Model | ROC-AUC, training years | ROC-AUC, test years | Gap |
|-------|-------------------------|---------------------|-----|
| Decision Tree | 0.781 | 0.577 | 0.204 |
| First Random Forest (no depth limit) | 0.944 | 0.644 | 0.300 |
| **Final Random Forest** (maximum depth 6) | 0.855 | 0.623 | 0.232 |

The overfitting is smaller but not gone, and it has a price: the first forest caught more test spikes (68.7% against 65.0%). We kept the simpler one because we do not choose settings on the test years. Part of the gap is probably not overfitting, because prices behaved differently after 2023.

The Decision Tree and baseline scores are in [model_results.csv](outputs/model_results.csv), the Random Forest scores are in [random_forest_results.csv](outputs/random_forest_results.csv), the checks above are in [class_imbalance_check.csv](outputs/class_imbalance_check.csv) and [overfitting_check.csv](outputs/overfitting_check.csv), the Decision Tree results by crop and region are in [outputs/tables/](outputs/tables/), and all charts are in [outputs/figures/](outputs/figures/).

## Limitations

- **Conflict is not included:** war and conflict strongly affect food prices in Ethiopia, but the model sees only past prices. No warning does not mean that a market is safe.
- **Other causes are missing:** weather, exchange rates, fuel shortages and policy changes are not in the data.
- **Estimated prices:** part of the World Bank data is estimated, and prices are not adjusted for inflation.
- **Possible optimism:** we compared several versions on the test years, so the reported recall may be slightly high.
- **Reduced wheat coverage:** only 45 of 129 wheat markets remain after cleaning.

## Future Work

- Add conflict, rainfall and exchange rate data.
- Recover the removed wheat series by correcting their units.
- Test gradient boosting, and find a way to explain the warnings of the Random Forest.
- Test warnings two to three months ahead.
- Build an SMS warning service and a simple dashboard, and test them with real users.

## Documentation and Contributing

The full project documentation is in [KDDM Full Documentation.pdf](KDDM%20Full%20Documentation.pdf). It covers the whole project in one file: the problem, the data, the use cases, the three algorithms, the results, the limitations and the next steps.

The report sections are also in [report/](report/) as separate Markdown files, starting with the [abstract](report/01_abstract.md). Sources are listed in [references.md](report/references.md).

Team members should follow the Git workflow in [CONTRIBUTING.md](CONTRIBUTING.md). To add a dependency, run `uv add <package>`, add the package to `requirements.txt` as well, and commit both files together with `uv.lock`.
