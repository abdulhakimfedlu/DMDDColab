# 4. Implementation and Results

This section explains how we built our models and what they achieved on years they had never seen. We used three algorithms: a Decision Tree first, and then regression and a Random Forest, to check if the results improve. It covers the tools and workflow (4.1–4.2), the modelling data, features and spike label (4.3–4.5), the time split and our protection against data leakage (4.6–4.7), the algorithms and the warning cutoff (4.8–4.9), and the results (4.10–4.14). Data cleaning and exploration are described in Section 3. Insights, recommendations and limitations are in Sections 5 and 6.

## 4.1 How the work is organised

The project is split into small notebooks, one per stage, and one combined notebook that runs the whole Decision Tree pipeline from the raw files. The second algorithm, regression, has its own notebook in `notebook_regression/`, and the third, the Random Forest, in `notebook_random_forest/`. Each notebook has an owner.

| Notebook | Owner | What it does | What it saves |
|----------|-------|--------------|---------------|
| `01_data_selection` | Abdulhakim | Loads the World Bank RTFP file and keeps the columns we need | `data/processed/01_rtfp_selected.csv` |
| `02_preprocessing` | Fitsum | Cleans the data, reshapes it to long format, removes price series with impossible jumps | `data/processed/02_rtfp_long_clean.csv`; figure `01_wheat_unit_problem.png` |
| `03_wfp_integration_validation` | Fikir | Prepares the WFP data and compares it with the World Bank prices | Figure `02_rtfp_vs_wfp.png` |
| `04_eda` | Dagim | Price changes, national price index, regional volatility | Figures `03_national_price_index.png`, `04_region_volatility.png` |
| `05_feature_engineering` | Jabez | Creates the five features and the spike label, and splits the data by time | `data/processed/05_train.csv`, `05_test.csv` |
| `06_decision_tree_model` | Abdulhakim | Trains the tree and chooses the warning cutoff | `outputs/decision_tree_model.joblib`; figure `06_decision_tree.png` |
| `07_evaluation_interpretation` | Fitsum | Tests the tree on the unseen years, compares it with simple methods, draws the full tree, explains the results by crop and by region | `outputs/model_results.csv`; `outputs/tables/results_by_commodity.csv`, `results_by_region.csv`; figures `07_confusion_matrix.png`, `07_decision_tree_full.png`, `07_feature_importance.png` |
| `decision_tree_final_notebook` | Abdulhakim | Joins notebooks 01 to 07 into one notebook that runs on its own from the raw files | – |
| `regression_comparison` | Abdulhakim | Second algorithm: tests logistic and linear regression and compares them with the tree on the same data and split | Figure `regression_comparison.png` |
| `random_forest_comparison` | Abdulhakim | Third algorithm: tests a Random Forest with more features and compares it with the tree on the same data and split | `outputs/random_forest_results.csv`, `random_forest_by_crop.csv`, `random_forest_feature_check.csv`; figures `random_forest_confusion_matrices.png`, `random_forest_feature_importance.png` |

Each notebook does one stage and passes its result to the next, so no step is repeated. Notebook 01 only selects the columns and notebook 02 only cleans them. Notebooks 03, 04 and 05 read the cleaned table of notebook 02. Notebook 06 trains the tree on the training file of notebook 05, and notebook 07 tests that tree on the test file. The notebooks must therefore be run in order. The combined notebook and the notebooks of the other two algorithms start from the raw file, so each of them also runs on its own.

## 4.2 Tools and team workflow

We used Python with pandas and NumPy for the data, scikit-learn for the Decision Tree, regression, the Random Forest and the metrics, matplotlib for the charts, and Jupyter notebooks (in VS Code). The packages are listed in `requirements.txt` (the versions are not pinned). The environment can be created with `uv` or with a normal `venv` and `pip`, as described in the README.

The code is shared through Git and GitHub. Each team member works on their own branch, pushes it, and opens a pull request. The team lead reviews and merges it (see `CONTRIBUTING.md`). The raw data files are never edited: every cleaned result is written as a new file in `data/processed/`. The Decision Tree and the Random Forest use `random_state=42`, so a rerun gives the same result.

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

The Decision Tree and regression use five features. The first three describe the recent price of one crop in one market, calculated separately for each market and crop. The last two were added later to improve the tree. All five use only information that is known before the month we predict.

| Feature | How it is calculated | What it tells the model |
|---------|----------------------|-------------------------|
| `pct_change` | This month's price divided by last month's price, minus 1, in percent | Did the price just jump? |
| `avg_change_3m` | Average of the last three monthly changes | Is there momentum? |
| `price_vs_12m_avg` | This month's price divided by the average of the last 12 months | Is the price high or low compared with its own normal? |
| `region_avg_change` | Average `pct_change` of the same crop across all markets of the same region in the same month | Are prices rising across the whole region? |
| `target_month` | The calendar month we are predicting (1 to 12) | Does the season matter? |

The first four features are percentages and ratios, so they do not depend on the unit, the currency scale or the price level. This makes markets and crops comparable.

The Random Forest uses these five features and 19 more, 24 in total. They come from the same price data, and they also use only the current and earlier months.

| New features | What they tell the model |
|---|---|
| `change_1m_ago`, `change_2m_ago`, `change_3m_ago`, `change_5m_ago` | What did the price do in earlier months? |
| `change_last_year` | What did the price do in the same season last year? |
| `volatility_6m`, `volatility_12m` | Does this price usually jump a lot? |
| `price_vs_6m_high`, `price_vs_12m_low` | Is the price near its recent high or low? |
| `national_change`, `national_change_3m` | Is this crop rising in the whole country? |
| `region_change_1m_ago` | Was the region already rising last month? |
| `price_vs_region`, `price_vs_region_12m` | Is this market more expensive than its neighbours, and is that new? |
| `other_crops_change` | Are the other crops in this market rising too? |
| `is_maize`, `is_teff_fao`, `is_wheat`, `is_sorghum` | Which crop is it? |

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
| 7 | Tuning on the test set | The tree settings were fixed in advance, and the forest settings were chosen on the training years (Section 4.11). The warning cutoff was chosen on 2021–2023 (Section 4.9) and not on the test years |
| 8 | A misleading metric | We report several metrics and compare with baselines, not accuracy alone |

**An honest remark.** The tree settings were not tuned. But the final model was chosen after we compared several versions on the test years, so the reported recall of 57.9% may be slightly optimistic. The same is true for the Random Forest and its 65.0%.

## 4.8 The algorithms: Decision Tree, regression and Random Forest

Our first algorithm is a Decision Tree. Our second is regression and our third is a Random Forest. Both are described at the end of this section.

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
| Decision Tree | Readable rules, no scaling, fast | Over-fits unless depth and leaf size are limited (we limit both) | **Chosen as main model** |
| Logistic regression | Simple, gives probabilities | Only linear patterns | **Tested as our second algorithm** (Section 4.11) |
| Random Forest | More accurate, less sensitive to a single tree | 300 trees, hard to explain | **Tested as our third algorithm**, best results (Section 4.11) |
| Gradient boosting | Often more accurate | Hundreds of boosting steps, hard to explain | Future work |
| k-nearest neighbours, SVM, neural network | Flexible | Slow at this size, need scaling or tuning, no explanation | Not suitable |

**The second algorithm: regression.** We used regression to check if a different algorithm improves the results. We tested two types, with the same five features and the same time split as the tree. The features are first put on the same scale, which the tree does not need.

- **Logistic regression** gives a spike score between 0 and 1, like the tree. It also uses balanced class weights.
- **Linear regression** predicts how much the price will change next month, in percent. It warns when the predicted change is above the crop's spike line.

**The third algorithm: Random Forest.** We used a Random Forest to check if a stronger model improves the results. It trains many trees, each on a slightly different part of the data, and lets them vote. One tree can be wrong, but many trees together are usually better. It uses the 24 features in Section 4.4.

| Setting | Value | Why |
|---|---|---|
| `n_estimators` | 300 | The number of trees that vote |
| `max_depth` | 6 | At most six questions in a row, which reduces overfitting (Section 4.11) |
| `min_samples_leaf` | 100 | No tiny, unreliable rules |
| `max_features` | `"sqrt"` | Each question looks at only a few features, so the trees differ from each other |
| `class_weight` | `"balanced"` | Spikes are rare, so they get more attention |
| `random_state` | 42 | The same result on every run |
| Warning cutoff | 0.358 | Chosen in the same way as for the tree (Section 4.9) |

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

![Confusion matrix of the Decision Tree on the test years](../outputs/figures/07_confusion_matrix.png)

*Figure 4.1. Confusion matrix of the final Decision Tree on the test years 2024–2026.*

How to read the results:

- The tree warns in 7,496 of 15,120 market-crop-months (49.6%) and catches 501 of the 866 real spikes (57.9%).
- Random guessing with the same number of warnings catches 49.2%, so the tree is about **9 points better than chance** in recall.
- Only 6.7% of the warnings are real spikes, against 5.7% of all months. A warned month is therefore about **1.17 times** as likely to be followed by a spike as an average month. About 93% of the warnings are false alarms.
- The higher recall costs precision and F1: both are lower than in the first version (F1 0.120 against 0.137). We accepted this on purpose, because for an early warning system a missed spike is worse than a false alarm.
- ROC-AUC, which does not depend on the cutoff, moved only from 0.559 to 0.577. The new tree does not rank months much better than the first one. It mainly works at a different balance between recall and false alarms.
- Accuracy (51.3%) says almost nothing here, because it is close to the 50.4% of random guessing.

### Second algorithm: did regression improve the results?

We tested regression on the same 15,120 test rows as the tree. Logistic regression gets its cutoff in the same way as the tree: the highest one that catches at least 90% of the spikes in 2021–2023, which is 0.393. **Regression did not improve the results.**

| Method | Spikes caught (of 866) | Recall | False alarms | Precision | Months flagged | ROC-AUC |
|---|---|---|---|---|---|---|
| **Decision Tree** | 501 | **0.579** | 6,995 | 0.067 | 49.6% | 0.577 |
| Logistic regression | 496 | 0.573 | 7,546 | 0.062 | 53.2% | 0.548 |
| Linear regression | 1 | 0.001 | 9 | 0.100 | 0.1% | 0.514 |

- **Logistic regression is almost as good as the tree.** It catches 5 fewer spikes and gives 551 more false alarms. The difference is small, so we keep the tree mainly because its rules are easier to explain.
- **Linear regression does not suit this problem.** It almost always predicts a small change, so it rarely reaches the spike line. Its average error (4.45 percentage points) is no better than assuming that the price will not change (4.38).

The chart is saved as `outputs/figures/regression_comparison.png`.

### Third algorithm: did the Random Forest improve the results?

We tested the Random Forest on the same 15,120 test rows. **It improved every overall measure**, but most of its warnings are still false alarms.

| Method | Spikes caught (of 866) | Recall | False alarms | Precision | F1 | Accuracy | Months flagged | ROC-AUC |
|---|---|---|---|---|---|---|---|---|
| Decision Tree (5 features) | 501 | 0.579 | 6,995 | 0.067 | 0.120 | 0.513 | 49.6% | 0.577 |
| **Random Forest (24 features)** | 563 | **0.650** | 6,527 | 0.079 | 0.142 | 0.548 | 46.9% | 0.623 |

![Confusion matrices of the Decision Tree and the Random Forest](../outputs/figures/random_forest_confusion_matrices.png)

*Figure 4.2. Confusion matrices of the Decision Tree and the Random Forest on the test years 2024–2026.*

- **It catches 62 more spikes with 468 fewer false alarms.** A month with a warning is about 1.39 times as likely to be followed by a spike as an average month. For the tree this is 1.17 times.
- **Precision is still low.** About 92% of the warnings are false alarms.
- **It helps for sorghum, wheat and maize, but not for teff.** Recall rises to 0.796 for sorghum, 0.722 for maize and 0.670 for wheat. Teff stays the hardest crop, and here the forest catches fewer spikes than the tree (0.338 against 0.377).
- **National prices matter most.** The most important features are `national_change` (0.196), `target_month` (0.160) and `national_change_3m` (0.155). The chart is saved as `outputs/figures/random_forest_feature_importance.png`.

**Is it the algorithm or the new features?** The forest has more features than the tree, so two things changed at the same time. To separate them, we trained both algorithms with both sets of features. Each model got its own cutoff in the same way.

| Algorithm | Features | Spikes caught | False alarms | Recall | Precision | Months flagged | ROC-AUC |
|---|---|---|---|---|---|---|---|
| Decision Tree | 5 | 501 | 6,995 | 0.579 | 0.067 | 49.6% | 0.577 |
| Decision Tree | 24 | 485 | 5,668 | 0.560 | 0.079 | 40.7% | 0.608 |
| Random Forest | 5 | 569 | 7,788 | 0.657 | 0.068 | 55.3% | 0.598 |
| Random Forest | 24 | 563 | 6,527 | 0.650 | 0.079 | 46.9% | 0.623 |

Both help. ROC-AUC rises by 0.021 with the new algorithm alone, by 0.031 with the new features alone, and by 0.046 with both. Recall alone would be misleading here: the forest with five features catches the most spikes, but only because it warns in 55.3% of months.

**Why the Decision Tree is still our main model.** The tree asks at most four questions, so we can show a user the reason for each warning. The forest combines 300 trees, so its warnings are much harder to explain. If only the scores mattered, we would choose the Random Forest.

### Class imbalance and overfitting

**Class imbalance.** Only 10.0% of the training rows and 5.7% of the test rows are spikes. We handle this with balanced class weights, a lower warning cutoff (Section 4.9) and measures that do not hide the problem (Section 4.10). To check that class weights are a good choice, we compared four methods. We used the training years only: we trained on the earlier years and checked on the next three years, four times (2012–2014, 2015–2017, 2018–2020 and 2021–2023). The table shows the average ROC-AUC on the years the model did not see.

| Method | Decision Tree | Random Forest |
|---|---|---|
| Nothing | 0.592 | 0.690 |
| **Balanced class weights (used)** | 0.633 | 0.703 |
| Fewer calm rows | 0.632 | 0.687 |
| Repeat spike rows | 0.633 | 0.707 |

Balanced class weights are better than doing nothing. Repeating spike rows gives almost the same result, so we kept the simpler method. We did not change the test years, because they must keep the real share of spikes.

**Overfitting.** A model overfits when it memorises the training years and does worse on new years. Our first Random Forest had no depth limit and showed the biggest gap. We compared four sizes of forest with the same four checks:

| `max_depth` | `min_samples_leaf` | ROC-AUC, years studied | ROC-AUC, years not seen | Gap |
|---|---|---|---|---|
| 4 | 100 | 0.871 | 0.684 | 0.187 |
| **6** | **100** | 0.901 | 0.703 | 0.197 |
| 8 | 50 | 0.928 | 0.710 | 0.218 |
| No limit (first version) | 50 | 0.955 | 0.712 | 0.243 |

We took the simplest forest whose score on unseen years is within one standard error (0.025) of the best one. The same check on the Decision Tree gave 0.633 for depth 4 and at most 0.652 for deeper trees. This difference is within the standard error, so we kept depth 4, which is easier to read.

The final models on the training and test years:

| Model | ROC-AUC, training years | ROC-AUC, test years | Gap |
|---|---|---|---|
| Decision Tree | 0.781 | 0.577 | 0.204 |
| First Random Forest (no depth limit) | 0.944 | 0.644 | 0.300 |
| **Final Random Forest** (`max_depth` 6) | 0.855 | 0.623 | 0.232 |

- **The overfitting is smaller, but not gone.** The gap of the forest fell from 0.300 to 0.232.
- **It has a price.** The first forest caught more spikes on the test years (68.7% against 65.0%). We still use the simpler one, because choosing settings by their test score would make the results look better than they are.
- **Part of the gap is probably not overfitting.** Even the small Decision Tree drops on the test years. Prices were calmer in 2024–2026, so what the models learned from earlier years fits less well.

## 4.12 What the tree learned

The full tree has depth 4 and 16 leaves. At the 0.30 cutoff, 13 of the 16 leaves give a warning, which is why the tree warns in about half of all months. The class labels in the drawings and rules use the normal 0.50 cutoff, so some boxes marked "No spike" still give a warning.

![Top two levels of the Decision Tree](../outputs/figures/06_decision_tree.png)

*Figure 4.3. The top two levels of the final tree. The full tree is saved as `outputs/figures/07_decision_tree_full.png`.*

**The first question is about the region.** The tree first asks whether the average price change of the same crop across the region is above **4.08%** this month. Above that line it leans towards "spike", at or below it towards "no spike". Both branches then ask about the calendar month, with the cut between August and September. In the training years, a row with a regional average above 4.08% was followed by a spike 21.4% of the time, against 5.9% for all other rows. In the test years the same rule gives 8.5% against 5.1%: the direction is the same, but the effect is much weaker.

**Feature importance.**

| Feature                                                   | Importance |
|-----------------------------------------------------------|------------|
| `region_avg_change` (regional average change)             | 0.549      |
| `target_month` (calendar month)                           | 0.281      |
| `price_vs_12m_avg` (price compared with 12-month average) | 0.103      |
| `pct_change` (latest monthly change)                      | 0.068      |
| `avg_change_3m` (3-month average change)                  | 0.000      |

![Feature importance of the Decision Tree](../outputs/figures/07_feature_importance.png)

*Figure 4.4. Feature importance of the final tree.*

The two added features carry 83% of the importance. In the first version the 3-month average change was the strongest feature; the final tree does not use it at all, because the regional average gives a stronger signal.

**The season matters.** In the training years, a spike followed in 12–20% of the rows when the predicted month was March to August, but in under 5% when it was September to December. This fits the harvest cycle, as new crops reach the markets in autumn, but we did not test this explanation. The tree also leans towards "spike" in some branches where the price has just fallen sharply (for example `pct_change` below −8.76% in January to August, when the regional average is at or below 0.27%), which may be a rebound. We did not test this either.

## 4.13 Results by crop and by region

We split the test results of the Decision Tree by crop and by region to see where the tree works and where it does not.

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
> **Other algorithms helped only partly.** Regression did not improve the results. The Random Forest did (65.0% recall, ROC-AUC 0.623), partly because of the algorithm and partly because of the new features. But even its warnings are false alarms 92% of the time. This suggests that past prices alone give only a weak signal.
>
> **Read the numbers with care.** The test years have fewer spikes than the training years and only 866 spikes in total, and the final version was chosen after we looked at test results for several versions. The recall may be slightly optimistic.
>
> **Teff is a weak spot** (37.7% recall with the tree and 33.8% with the Random Forest), and results for regions with fewer than 20 real spikes are not reliable.

## 4.15 Files produced

| File | Content | Created by |
|------|---------|------------|
| `outputs/model_results.csv` | Scores of the tree and the baselines (table in 4.11) | Notebook 07 |
| `outputs/tables/results_by_commodity.csv`, `outputs/tables/results_by_region.csv` | Results of the tree by crop and by region (4.13) | Notebook 07 |
| `outputs/decision_tree_model.joblib`, `outputs/figures/06_decision_tree.png` | The trained tree with its cutoff, and Figure 4.3 | Notebook 06 |
| `outputs/figures/07_confusion_matrix.png`, `07_feature_importance.png`, `07_decision_tree_full.png` | Figures 4.1 and 4.4, and the full tree | Notebook 07 |
| `outputs/figures/regression_comparison.png` | Decision Tree and regression compared (4.11) | Notebook `regression_comparison` |
| `outputs/random_forest_results.csv`, `outputs/random_forest_by_crop.csv` | Scores of the Random Forest and the tree, in total and by crop (4.11) | Notebook `random_forest_comparison` |
| `outputs/random_forest_feature_check.csv` | Both algorithms with 5 and 24 features (4.11) | Notebook `random_forest_comparison` |
| `outputs/class_imbalance_check.csv`, `outputs/random_forest_settings_check.csv`, `outputs/overfitting_check.csv` | Checks of class imbalance and overfitting (4.11) | Notebook `random_forest_comparison` |
| `outputs/figures/random_forest_confusion_matrices.png`, `random_forest_feature_importance.png` | Figure 4.2 and the importance chart of the forest | Notebook `random_forest_comparison` |
