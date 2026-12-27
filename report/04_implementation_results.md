# 4. Implementation and Results

This section explains how we built the Decision Tree and what it achieved on years it had never seen. It covers the tools and workflow (4.1–4.2), the modelling data, features and spike label (4.3–4.5), the time split and our protection against data leakage (4.6–4.7), the model and its warning cutoff (4.8–4.9), and the results (4.10–4.14). Data cleaning and exploration are described in Section 3. Insights, recommendations and limitations are in Sections 5 and 6.

## 4.1 How the work is organised

The project is split into small notebooks, one per stage, and one combined notebook that runs the whole pipeline from the raw files. Each notebook has an owner.

| Notebook | Owner | What it does | What it saves |
|----------|-------|--------------|---------------|
| `01_data_selection` | Abdulhakim | Loads the World Bank RTFP file and keeps the columns we need | `data/processed/01_rtfp_selected.csv` |
| `02_preprocessing` | Fitsum | Cleans the data, reshapes it to long format, removes price series with impossible jumps | `data/processed/02_rtfp_long_clean.csv` |
| `03_wfp_integration_validation` | Fikir | Prepares the WFP data and compares it with the World Bank prices | Figure `02_rtfp_vs_wfp.png` |
| `04_eda` | Dagim | Price changes, national price index, regional volatility | Figures `03_national_price_index.png`, `04_region_volatility.png` |
| `05_features_target_split` | Jabez | First, simpler version of the features, target and split (not used by the final model) | `data/processed/05_features_target.csv`, `05_train.csv`, `05_test.csv` |
| `06_decision_tree_model` | Abdulhakim | Builds the final features and label, splits by time, trains and improves the tree, tests it | `outputs/model_results.csv`, `results_by_crop.csv`, `results_by_region.csv`; figures `06_confusion_matrix.png`, `06_decision_tree.png`, `06_feature_importance.png` |
| `07_evaluation_interpretation` | Fitsum | Rebuilds the tree, draws the full tree, explains the results by crop and by region | Figure `07_decision_tree_full.png`; `outputs/tables/results_by_commodity.csv`, `results_by_region.csv` |
| `00_final_combined` | Abdulhakim | Joins notebooks 01 to 07 into one notebook that runs on its own from the raw files | – |

Notebooks 03, 04, 05 and 07 read the cleaned table saved by notebook 02. Notebook 06 does not depend on the other notebooks: it reads the raw RTFP file and repeats the cleaning with the same rules, so it also runs when the others are not finished. Notebook 05 is an earlier version. It uses three lagged features, a fixed 10% spike line and an 80/20 split by date. The final model uses the version in notebook 06, because each crop needs its own spike line (Section 4.5).

## 4.2 Tools and team workflow

We used Python with pandas and NumPy for the data, scikit-learn for the Decision Tree and the metrics, matplotlib for the charts, and Jupyter notebooks (in VS Code). The packages are listed in `requirements.txt` (the versions are not pinned). The environment can be created with `uv` or with a normal `venv` and `pip`, as described in the README.

The code is shared through Git and GitHub. Each team member works on their own branch, pushes it, and opens a pull request. The team lead reviews and merges it (see `CONTRIBUTING.md`). The raw data files are never edited: every cleaned result is written as a new file in `data/processed/`. The Decision Tree uses `random_state=42`, so a rerun gives the same result.

## 4.3 Data used for the model

The model is trained and tested on the World Bank Real-Time Food Prices (RTFP) data only. The WFP files are used for validation, never for training. After preparation (Section 3) the modelling table looks like this:

| Step | Result |
|------|--------|
| RTFP raw file | 31,070 rows × 74 columns, 130 markets, 13 regions, January 2007 to November 2026 |
| Missing values and duplicate rows | None |
| Cleaning | 239 "Market Average" rows removed (they are national averages, not markets); Bichena corrected to Amhara |
| Reshape to long format | 123,324 rows (one row per market, crop and month) |
| Impossible price jumps | 84 wheat series removed. In these series the price doubles or halves within one month. The most likely cause is a unit change from per kg to per 100 kg. It happened at different times in different markets, mostly between 2012 and 2020 |
| Final table | 103,248 rows: 129 markets for maize, sorghum and teff, 45 markets for wheat |

To check the World Bank prices we compared them with the WFP prices for the same market, crop and month (8,944 matches). The correlations are 0.99 for maize, 0.95 for wheat, 0.89 for teff and 0.86 for sorghum. For maize this is not a fully independent check, because about 90% of the prices are identical in both sources.

## 4.4 Features

The model uses five features. The first three describe the recent price of one crop in one market, calculated separately for each market and crop. The last two were added later to improve the tree. All five use only information that is known before the month we predict.

| Feature | How it is calculated | What it tells the model |
|---------|----------------------|-------------------------|
| `pct_change` | This month's price divided by last month's price, minus 1, in percent | Did the price just jump? |
| `avg_change_3m` | Average of the last three monthly changes | Is there momentum? |
| `price_vs_12m_avg` | This month's price divided by the average of the last 12 months | Is the price high or low compared with its own normal? |
| `region_avg_change` | Average `pct_change` of the same crop across all markets of the same region in the same month | Are prices rising across the whole region? |
| `target_month` | The calendar month we are predicting (1 to 12) | Does the season matter? |

The first four features are percentages and ratios, so they do not depend on the unit, the currency scale or the price level. This makes markets and crops comparable.

## 4.5 The prediction target

For every row (one market, one crop, one month) the model answers one yes/no question: **"Will next month's price increase be a spike?"**

- We calculate `next_change`, the price change of the following month, by shifting the monthly change back by one step. Features describe month *t* and the label describes month *t+1*, which is what makes this a prediction.
- For each crop the spike line is the 90th percentile of `next_change`, calculated on the training years only. A row is labelled a spike (1) if next month's increase is above its crop's line, otherwise 0. A spike is therefore one of the largest 10% of monthly increases of that crop.

| Crop    | Spike line (monthly increase) |
|---------|-------------------------------|
| Maize   | 13.25%                        |
| Sorghum | 11.19%                        |
| Teff    | 7.01%                         |
| Wheat   | 11.34%                        |

The lines differ because crops differ in volatility: a 7% jump is unusual for teff, while maize regularly moves more. "Top 10%" is our own choice and not an official definition (see Section 6).

## 4.6 Time-based split

Because this is a forecasting problem, we split the data by time and never shuffle it.

| Part     | Period (predicted month)      | Rows   | Share of spikes   |
|----------|-------------------------------|--------|-------------------|
| Training | January 2008 to December 2023 | 82,944 | 10.0%             |
| Test     | January 2024 to November 2026 | 15,120 | 5.7% (866 spikes) |

The test years contain fewer spikes than the training years, so the test is harder. Prices were calmer in 2024–2026 than in the crisis years the model learned from. Results on the two periods cannot be compared directly.

## 4.7 Avoiding data leakage

Data leakage means that information from the future or from the test set slips into training, which makes a model look better than it is. We took these steps:

| # | Risk | What we did |
|---|------|-------------|
| 1 | A random split puts future rows in training | Time-based split: train up to 2023, test on 2024–2026 |
| 2 | Spike lines calculated on all data use test-year information | Spike lines come from training years only and are applied unchanged to the test years |
| 3 | Features that look ahead | All features use the current and previous months only |
| 4 | Rolling windows that mix markets or crops | The first three features are calculated inside each market-crop series. The regional average uses only prices of the same month |
| 5 | The target visible in the features | The label is shifted: features describe month *t*, the label describes month *t+1* |
| 6 | Validation data entering the model | WFP data is used for checking only |
| 7 | Tuning on the test set | The tree settings were fixed in advance. The warning cutoff was chosen on 2021–2023 (Section 4.9) and not on the test years |
| 8 | A misleading metric | We report several metrics and compare with baselines, not accuracy alone |

**An honest remark.** The tree settings were not tuned. But the final model was chosen after we compared several versions on the test years, so the reported recall of 57.9% may be slightly optimistic.

## 4.8 The algorithm: Decision Tree

A Decision Tree asks a chain of yes/no questions about the features, for example "Is the average price change across the region above 4.08%?". Each answer sends the row down a branch until it reaches a final box (a leaf). We trained **one** tree with settings chosen in advance:

| Setting | Value | Why |
|---------|-------|-----|
| `max_depth` | 4 | At most four questions in a row, so the tree stays readable and does not memorise the training data |
| `min_samples_leaf` | 100 | Every final box has at least 100 rows, so there are no tiny, unreliable rules |
| `class_weight` | `"balanced"` | Spikes are rare, so the tree pays extra attention to them |
| `random_state` | 42 | The same result on every run |
| Warning cutoff | 0.30 (0.303 exactly) | Lower than the usual 0.50 so that more spikes are caught (Section 4.9) |

**Why a Decision Tree.** We can show exactly why a warning was raised, which a food-security officer will trust more than a black box. It works with a few numeric features without scaling, handles rare events through class weights, trains in seconds, and fits the course requirement to do one type of analysis clearly.

| Algorithm | Strength | Weakness for this project | Verdict |
|-----------|----------|---------------------------|---------|
| Decision Tree | Readable rules, no scaling, fast | Over-fits unless depth and leaf size are limited (we limit both) | **Chosen** |
| Logistic regression | Simple, gives probabilities | Only linear patterns | Good alternative |
| Random forest, gradient boosting | Often more accurate | Hundreds of trees or boosting steps, hard to explain | Future work |
| k-nearest neighbours, SVM, neural network | Flexible | Slow at this size, need scaling or tuning, no explanation | Not suitable |

## 4.9 The warning cutoff and how we improved the model

The tree gives every month a spike score between 0 and 1. Normally it warns when the score is 0.50 or higher. For an early warning system a missed spike is worse than a false alarm, so we use a lower cutoff. To choose it without the test years, we trained a practice tree on data up to 2020 (with spike lines from those years only) and checked it on 2021–2023. We took the highest cutoff that still catches at least 90% of the spikes there. The result is **0.303**: on 2021–2023 it catches 90.5% of spikes and flags 67.5% of months.

Our first tree used three features and the normal cutoff. We kept the algorithm and the tree settings and made two changes:

|              Step                                             | Recall    | Precision | Months flagged |
|---------------------------------------------------------------|-----------|-----------|----------------|
| First version: 3 features, cutoff 0.50                        | 37.8%     | 8.4%      | 25.8%          |
| Add the regional average and the calendar month (cutoff 0.50) | 37.4%     | 7.9%      | 27.0%          |
| Lower the cutoff to 0.30                                      | **57.9%** | 6.7%      | 49.6%          |

**The gain comes from the lower cutoff, not from the new features.** With the new features and the normal cutoff the recall did not rise (37.4%). The cutoff moves the tree to a different balance: more warnings, so more real spikes caught, but also more false alarms.

## 4.10 Evaluation metrics and baselines

Spikes are rare (5.7% of test rows), so **accuracy is misleading**: a model that always says "no spike" would be right 94.3% of the time and catch nothing. We use these measures instead:

| Metric | Question it answers |
|--------|---------------------|
| Precision | When the model warns, how often is it a real spike? |
| Recall | Of all real spikes, how many did the model catch? |
| F1 | One number that balances precision and recall |
| Months flagged | What share of all market-crop-months receives a warning? |
| ROC-AUC | How well does the score rank risky months above safe months, whatever the cutoff? (0.5 = chance, 1.0 = perfect) |
| Confusion matrix | The four outcomes: correct calm months, false alarms, missed spikes, caught spikes |

We compare the tree with three simple methods: the rule "if this month is a spike, next month will be one too", random guessing with the same share of warnings as the tree, and always predicting a spike.

## 4.11 Test results (2024–2026, unseen years)

| Method | Accuracy | Precision | Recall | F1 | Months flagged |
|--------|----------|-----------|--------|----|----------------|
| **Decision Tree (5 features, cutoff 0.30)** | 0.513 | 0.067 | **0.579** | 0.120 | 49.6% |
| Decision Tree, 5 features, cutoff 0.50 | 0.715 | 0.079 | 0.374 | 0.131 | 27.0% |
| Decision Tree, first version (3 features, cutoff 0.50) | 0.728 | 0.084 | 0.378 | 0.137 | 25.8% |
| Rule: spike now → spike next month | 0.897 | 0.100 | 0.100 | 0.100 | 5.8% |
| Random guessing (same share of warnings) | 0.504 | 0.057 | 0.492 | 0.102 | 49.5% |
| Always predict spike | 0.057 | 0.057 | 1.000 | 0.108 | 100% |

The ROC-AUC of the final tree is **0.577**. The first version had 0.559 and chance is 0.5.

### Confusion matrix

|                      | Predicted: no spike    | Predicted: spike     |
|----------------------|------------------------|----------------------|
| **Actual: no spike** | 7,259 (correctly calm) | 6,995 (false alarms) |
| **Actual: spike**    | 365 (missed spikes)    | 501 (caught spikes)  |

![Confusion matrix of the Decision Tree on the test years](../outputs/figures/06_confusion_matrix.png)

*Figure 4.1. Confusion matrix of the final Decision Tree on the test years 2024–2026.*

How to read the results:

- The tree warns in 7,496 of 15,120 market-crop-months (49.6%) and catches 501 of the 866 real spikes (57.9%).
- Random guessing with the same number of warnings catches 49.2%, so the tree is about **9 points better than chance** in recall.
- Only 6.7% of the warnings are real spikes, against 5.7% of all months. A warned month is therefore about **1.17 times** as likely to be followed by a spike as an average month. About 93% of the warnings are false alarms.
- The higher recall costs precision and F1: both are lower than in the first version (F1 0.120 against 0.137). We accepted this on purpose, because for an early warning system a missed spike is worse than a false alarm.
- ROC-AUC, which does not depend on the cutoff, moved only from 0.559 to 0.577. The new tree does not rank months much better than the first one. It mainly works at a different balance between recall and false alarms.
- Accuracy (51.3%) says almost nothing here, because it is close to the 50.4% of random guessing.

## 4.12 What the tree learned

The full tree has depth 4 and 16 leaves. At the 0.30 cutoff, 13 of the 16 leaves give a warning, which is why the tree warns in about half of all months. The class labels in the drawings and rules use the normal 0.50 cutoff, so some boxes marked "No spike" still give a warning.

![Top two levels of the Decision Tree](../outputs/figures/06_decision_tree.png)

*Figure 4.2. The top two levels of the final tree. The full tree is saved as `outputs/figures/07_decision_tree_full.png`.*

**The first question is about the region.** The tree first asks whether the average price change of the same crop across the region is above **4.08%** this month. Above that line it leans towards "spike", at or below it towards "no spike". Both branches then ask about the calendar month, with the cut between August and September. In the training years, a row with a regional average above 4.08% was followed by a spike 21.4% of the time, against 5.9% for all other rows. In the test years the same rule gives 8.5% against 5.1%: the direction is the same, but the effect is much weaker.

**Feature importance.**

| Feature                                                   | Importance |
|-----------------------------------------------------------|------------|
| `region_avg_change` (regional average change)             | 0.549      |
| `target_month` (calendar month)                           | 0.281      |
| `price_vs_12m_avg` (price compared with 12-month average) | 0.103      |
| `pct_change` (latest monthly change)                      | 0.068      |
| `avg_change_3m` (3-month average change)                  | 0.000      |

![Feature importance of the Decision Tree](../outputs/figures/06_feature_importance.png)

*Figure 4.3. Feature importance of the final tree.*

The two added features carry 83% of the importance. In the first version the 3-month average change was the strongest feature; the final tree does not use it at all, because the regional average gives a stronger signal.

**The season matters.** In the training years, a spike followed in 12–20% of the rows when the predicted month was March to August, but in under 5% when it was September to December. This fits the harvest cycle, as new crops reach the markets in autumn, but we did not test this explanation. The tree also leans towards "spike" in some branches where the price has just fallen sharply (for example `pct_change` below −8.76% in January to August, when the regional average is at or below 0.27%), which may be a rebound. We did not test this either.

## 4.13 Results by crop and by region

We split the test results by crop and by region to see where the tree works and where it does not.

| Crop    | Test rows | Real spikes | Recall | F1    |
|---------|-----------|-------------|--------|-------|
| Sorghum | 4,515     | 284         | 0.651  | 0.144 |
| Maize   | 4,515     | 284         | 0.648  | 0.137 |
| Wheat   | 1,575     | 94          | 0.585  | 0.125 |
| Teff    | 4,515     | 204         | 0.377  | 0.069 |

Sorghum and maize are the easiest crops (about 65% recall), wheat follows (58.5%), and teff is the hardest (37.7%). Teff has the fewest spikes (4.5% of its test rows) and the lowest spike line (7.01%). Its prices change in small, steady steps (standard deviation of the monthly change 4.56, against 9.08 for maize), so there is less for the tree to detect. Wheat has fewer test rows because only 45 markets remain after cleaning.

| Region      | Real spikes | Recall |            |
|-------------|-------------|--------|------------|
| Tigray      | 210         | 0.667  |            |
| Oromia      | 208         | 0.572  |            |
| SNNPR       | 118         | 0.678  |            |
| Amhara      | 111         | 0.514  |            |
| Somali      | 76          | 0.447  |            |
| Afar        | 71          | 0.521  |            |
| Gambela     | 34          | 0.588  |            |
| B. Gumuz    | 18          | 0.444  | few spikes |
| Addis Ababa | 11          | 0.273  | few spikes |
| Dire Dawa   | 6           | 0.167  | few spikes |
| Harari      | 3           | 0.667  | few spikes |

Tigray and Oromia have the most real spikes. Among the regions with at least 20 real spikes, recall is highest in SNNPR (67.8%) and Tigray (66.7%) and lowest in Somali (44.7%). The four regions with fewer than 20 real spikes should not be over-read: with 3 or 6 spikes, one more or one fewer correct prediction changes the recall a lot. The 20-spike line is a rule of thumb, not a statistical test.

## 4.14 What the results mean

> **A screening tool, not a forecast.** The tree catches about 58% of the spikes one month ahead, which is better than chance, but it warns in about half of all months and most warnings (93%) are false alarms. It can help decide which markets and crops to look at first. It should not be used to make decisions on its own.
>
> **The gain is modest.** The tree ranks months only a little better than chance (ROC-AUC 0.577). Most of the higher recall comes from accepting more warnings, not from a better model.
>
> **Read the numbers with care.** The test years have fewer spikes than the training years and only 866 spikes in total, and the final version was chosen after we looked at test results for several versions. The recall may be slightly optimistic.
>
> **Teff is a weak spot** (37.7% recall), and results for regions with fewer than 20 real spikes are not reliable.

## 4.15 Files produced

| File | Content | Created by |
|------|---------|------------|
| `outputs/model_results.csv` | Scores of the tree and the baselines (table in 4.11) | Notebook 06 |
| `outputs/results_by_crop.csv`, `outputs/results_by_region.csv` | Real spikes, recall and F1 by crop and by region | Notebook 06 |
| `outputs/tables/results_by_commodity.csv`, `outputs/tables/results_by_region.csv` | The same tables with the number of test rows (4.13) | Notebook 07 |
| `outputs/figures/06_confusion_matrix.png`, `06_decision_tree.png`, `06_feature_importance.png` | Figures 4.1 to 4.3 | Notebook 06 |
| `outputs/figures/07_decision_tree_full.png` | The full tree | Notebook 07 |
