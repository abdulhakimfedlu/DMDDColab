# 2. Introduction and Literature Review

## 2.1 Background

Many people in Ethiopia depend on the same few cereals. In a national survey from 2004/05, maize, teff, wheat and sorghum supplied more than half of the calories people ate (Berhane et al., 2012). When cereal prices are high, families feel it: a study of Ethiopian households found that they ate fewer meals and switched to foods they liked less, and that the urban poor were affected most (Matz et al., 2015).

The long term picture is also dramatic. In our own price index, prices at the end of the series stood at about 43 times their January 2007 level for maize, 41 times for sorghum, 37 times for wheat and 26 times for teff (Figure 2.1). Part of this is general inflation, but it is the sudden monthly jump that is hardest to plan for.

![Price index of the four cereals](../outputs/figures/03_national_price_index.png)

*Figure 2.1. Price index of the four cereals (median market, January 2007 = 100). Wheat uses the 45 markets that passed our unit check.*

**What we mean by a spike.** There is no single official definition. We call a monthly price increase a spike when it is above the 90th percentile of that crop's monthly price changes in the training years (2008–2023). About 10% of all months in the training years are spikes. We apply the same limits, unchanged, to the test years. The exact limit for each crop is given in Section 4.

## 2.2 Why we chose this topic

The problem is real and close to home, because every member of the team sees food prices move in daily life. It has possible users, including humanitarian agencies, food security offices, cooperatives and traders. The data are public, so anyone can check our work. Finally, the topic uses every step of the KDD process, from messy files in different formats to a model that can be tested.

## 2.3 Literature review

**Detecting unusual prices.** Two well known tools already look for abnormal food prices. The WFP Alert for Price Spikes (ALPS) compares the current price in a market with its normal seasonal trend and places the gap in one of four classes: normal, stress, alert or crisis (World Food Programme [WFP], 2014). The Food and Agriculture Organization uses an indicator of price anomalies based on quarterly and yearly growth rates (Baquedano, 2015). Both judge whether today's price is already abnormal. Our project asks a different question: what is likely to happen next month?

**Filling gaps in price data.** Price surveys in fragile countries are often incomplete. Andrée (2021) developed a machine learning method that estimates missing local prices from the surveys that are available. This line of work underlies the Real Time Food Prices data that we use (World Bank, 2026). It gives us long and complete series, but it also means that some values are estimates, so we checked them against WFP records (WFP, 2026). The check is not fully independent, because the World Bank data is partly built from WFP prices.

**Predicting prices with machine learning.** Ogol et al. (2025) compared several models on WFP prices for Kenya, including a decision tree, random forest and gradient boosting. Their best model combined two boosting methods and reached an R² of 0.994. That study predicts the price itself. We predict whether an unusually large increase will follow, which is a rare event and a harder target, so the two sets of scores should not be compared directly.

**Conflict and food in Ethiopia.** Abay et al. (2023) studied households during the war in Tigray. There, the share that could not buy teff rose from about 5% in October 2020 to 23% in May 2021, and higher prices were the main reason households gave. This shows that conflict can change a food market in a way that past prices alone would not reveal.

**The gap we address.** The two tools above describe the present, and stronger prediction models are often difficult to explain. We test how far a small model that anyone can read can go in giving an early warning for Ethiopian markets, and we report openly where it fails.
