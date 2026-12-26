# 1. Abstract

Most Ethiopian households depend on a few staple cereals, so a sudden jump in the price of maize, teff, wheat or sorghum is felt quickly. A warning before the jump would give aid agencies, government offices and traders time to prepare. This project asks whether the recent price history of a market is enough to warn, one month ahead, that a price spike is likely.

We followed the Knowledge Discovery in Databases (KDD) process. We used monthly World Bank prices for four staple cereals in 129 Ethiopian markets from 2007 to 2026, and checked them against World Food Programme (WFP) records. We defined a spike as a monthly price increase above the 90th percentile of that crop's monthly price changes in the training years (2008–2023). We built five features that are known before the month we predict, and trained one Decision Tree classifier on 2008 to 2023. We then tested it on 2024 to 2026, which was not used for training.

On the test years the tree caught 57.9% of real spikes (501 of 866), while random guessing with a similar number of warnings catches 49.2%. Our first version caught 37.8%. The gain comes mainly from a lower warning cutoff, which we chose because a missed spike is more costly than a false alarm. This also means many false alarms: only 6.7% of the warnings were followed by a spike. The strongest signal is the average price change across the region, followed by the time of year. The model is better than chance, but the advantage is modest.

We therefore present the system as a screening tool that shows people where to look first. Its biggest limitation is the political situation of Ethiopia. Conflict in different regions strongly affects food prices, and our model cannot take it into account.
