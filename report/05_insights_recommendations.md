# 5. Insights and Recommendations

This section explains what our results mean in practice and how we suggest using them. The numbers come from Sections 3 and 4.

## 5.1 Insights

- **Past prices give a weak but real signal.** The Decision Tree caught 57.9% of the price spikes in 2024–2026, against 49.2% for random guessing with a similar number of warnings. This is better than chance.
- **A stronger model helps, but only partly.** Regression did not improve the results: logistic regression caught 57.3% of the spikes and linear regression only 1 of 866. The Random Forest did, with 65.0% caught and fewer false alarms. Still, only 7.9% of its warnings were correct, against 6.7% for the tree.
- **More information from the same prices also helps.** New features, such as the national price change, improved both the tree and the Random Forest.
- **A simpler forest is more honest, but catches less.** Limiting the depth of the Random Forest made the gap between training and test scores smaller, but the share of spikes caught fell from 68.7% to 65.0%.
- **The wider area matters more than the single market.** In the Decision Tree, the average price change of the same crop across the region is the strongest feature (55% of the importance). In the Random Forest, it is the change across the whole country. When a crop becomes more expensive across a region, its markets are more likely to see a spike next month.
- **The season matters.** The calendar month is the second strongest feature (28%). In the training years, spikes were more common when the predicted month was March to August than when it was September to December.
- **Crops behave differently.** The Decision Tree works best for sorghum and maize (about 65% of spikes caught) and worst for teff (38%). Teff is also the hardest crop for the Random Forest (34%). Teff prices are the most stable, so there is less for the model to detect.
- **Some regions are less stable than others.** Prices change most in Gambela, Benishangul Gumuz and Afar, and least in Amhara and Addis Ababa.


## 5.2 Recommendations

1. **Use the model as a first check only.** A warning should lead to a closer look at a market, not directly to a decision to buy, sell or send aid.
2. **Confirm each warning with people on the ground.** Traders, market monitors and local offices know about road closures, conflict and shortages that the model cannot see.
3. **Watch the whole region, not one market.** In the training years, a regional average increase above about 4% in one month was the clearest warning sign.
4. **Pay more attention from March to August.** Spikes were more frequent in these months, so prices should be checked more closely.
5. **Do not rely on the model alone for teff.** It misses most teff spikes, so teff needs other sources of information.
6. **Do not treat "no warning" as safe.** The model missed 365 of the 866 real spikes in the test years.

In these recommendations, "the model" is the Decision Tree, our main model. The Random Forest caught more spikes, but its warnings are harder to explain to a user. The recommendations are for aid agencies, government offices and traders who follow cereal prices. The limits of the model are described in Section 6.
