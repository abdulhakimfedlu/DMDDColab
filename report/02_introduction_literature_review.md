# 2. Introduction and Literature Review

## 2.1 Introduction

Maize, teff, wheat and sorghum are four of the most important foods in Ethiopia. In a national survey from 2004/05, these four crops supplied more than half of the calories people ate (Berhane et al., 2012). When their prices rise suddenly, many families feel it quickly. For example, the disposable income of daily labourers in Ethiopia fell sharply when food prices soared in 2007–2008, and their wages did not catch up in the short run (Headey et al., 2012).

A warning before a price jump would give aid organisations, government offices and traders some time to prepare. This is the idea behind our project. We want to answer one yes/no question:

> **Will the price of this crop, in this market, spike next month?**

We call a price increase a **spike** when the next month's increase is above that crop's 90th-percentile threshold calculated from the 2008–2023 training years. We apply each crop-specific threshold unchanged to later months. This is our own definition, not an official one. The exact limits are given in Section 4.

Our main data is the World Bank's Real-Time Food Prices for Ethiopia (Andrée, 2021b). It has monthly prices for each market from January 2007 to November 2026. Not every price in it was collected directly in a market: the World Bank uses machine learning to estimate the missing ones. For this reason, we also compared it with food prices from the World Food Programme (WFP, n.d.). We used the WFP prices only for checking, not for training the model.

To make the predictions we used a **Decision Tree**, a model that asks a short series of yes/no questions and then gives an answer. We chose it because its rules are easy to read and explain. We trained it on the years up to 2023 and tested it on 2024–2026, so it was tested on months it was not trained on.

The project has limits. The model learns only from past prices and the time of year. It does not know about conflict, weather or government decisions, which can also affect prices. We therefore see it as a first screening tool that shows where to look more closely, not as an exact forecast.

The rest of the report is organised as follows. Section 3 describes the data and how we prepared it. Section 4 explains the model and its results. Section 5 gives our insights and recommendations, and Section 6 covers the limitations and next steps.

## 2.2 Literature Review

This section looks at earlier work on three questions: why food prices matter in Ethiopia, how other people have predicted prices and food crises, and how to judge a model when the event is rare.

**Food prices and families in Ethiopia.** Matz et al. (2015) followed urban and rural households in Ethiopia and compared their food situation with prices collected in local markets. When cereal prices were high, families ate fewer meals and switched to foods they liked less. The effect was strongest for the urban poor. However, not every measure got worse: the study found no clear change in the number of calories people ate. This supports our choice to focus on cereals, and it shows why an early warning could be useful.

**Filling gaps in price data.** Market prices are often missing, especially in countries affected by conflict. Andrée (2021a) used machine learning to estimate the missing prices from the ones that were collected, using World Food Programme surveys in 25 countries. The paper reports that the estimates are often about as accurate as measuring prices directly. Our main dataset comes from this work, so we rely on these estimates too.

**Predicting prices and crises.** Abraha (2021) predicted the prices of two Ethiopian crops, coffee and sesame, with four machine learning models, including a random forest. Models that used time patterns together with measures such as moving averages did better than the baseline they were compared with. Our features follow a similar idea, because most of them are also calculated from past prices.

Andrée et al. (2020) predicted food crises, not prices, in districts of 21 developing countries. They used a random forest, which combines many decision trees, with data on food prices, conflict, weather and land. Compared with existing expert forecasts, their model missed far fewer crises but gave somewhat more false alarms. We face the same trade-off. Like them, we treat a missed event as a serious mistake, so we accept more false alarms.

**Judging a model when the event is rare.** Spikes are rare, and this makes some scores misleading. Andrée et al. (2020) point out that a model that never predicts a new crisis could still be more than 95% accurate. Saito and Rehmsmeier (2015) show that accuracy can look fine on this kind of data while precision reveals the problem, and they warn that ROC plots can also give a false impression. For this reason, we do not rely on accuracy. We report recall and precision together, never ROC-AUC on its own, and compare our model with simple baselines.

**Where our project fits.** None of the studies above predicts price spikes for single staple crops in Ethiopian markets. Our project tries this for maize, teff, wheat and sorghum. We use one small Decision Tree instead of a random forest. A random forest may be more accurate, but the rules of a single tree can be read and explained.
