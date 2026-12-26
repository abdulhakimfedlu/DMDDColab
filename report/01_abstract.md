# 1. Abstract

Sudden increases in food prices make it harder for families to afford food. This project tests whether past prices can warn us, one month ahead, that the price of a staple crop will spike in an Ethiopian market. We studied maize, teff, wheat and sorghum, using World Bank monthly prices from January 2007 to November 2026. For each crop, we define a spike using the 90th percentile of monthly increases in the 2008–2023 training period, then apply that threshold unchanged to later months.

We cleaned the data and compared it with 8,944 matching prices from the World Food Programme. The two sources broadly agree, with correlations from 0.86 to 0.99. We then trained a Decision Tree with five features on the years 2008–2023 and tested it on 2024–2026.

The model caught 57.9% of the spikes in the test years, compared with about 49% for random guessing with a similar number of warnings. However, only 6.7% of its warnings were followed by a spike, and its ROC-AUC was 0.577, where 0.5 is chance. The most useful information was the average price change across the region, followed by the time of year.

The model is therefore only slightly better than chance. It can help show which markets to look at first, but it should not be used alone to make decisions. Adding data on weather, conflict and exchange rates may improve it.
