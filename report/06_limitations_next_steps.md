# 6. Limitations and Next Steps

## 6.1 The biggest limitation: the political situation of Ethiopia

The biggest limitation of this project is the political situation of our country. Ethiopia has experienced war and conflict in different regions, and food prices are highly influenced by these events. The war in Tigray lasted from 2020 to 2022. In 2026, the Famine Early Warning Systems Network still reported fighting in Amhara and Oromia that disrupted trade and markets (FEWS NET, 2026a, 2026b).

Conflict can close a road, stop trucks, empty a market or force people to leave their farms. Prices can then change within days. Our application currently cannot consider this, because it sees only past prices. When and where a conflict will start, and how long it will last, cannot be determined reliably by any person or any machine.

For example, suppose maize in a town has been stable for a year, so the model says "no spike". The next week fighting closes the main road and the price rises by 30%. The model followed its rules correctly, but the cause was outside the data. For this reason, no alarm does not mean that a market is safe, and reports from people on the ground must come first.

## 6.2 Other limitations

- **Possible optimism.** We compared several versions on the test years before choosing the final one, so the recall of 57.9% may be slightly high. The same is true for the 65.0% of the Random Forest. All comparisons between algorithms use the same test years.
- **Some overfitting remains.** All models score better on the training years than on the test years. We made the gap of the Random Forest smaller, but did not remove it. Part of the gap is probably because prices behaved differently after 2023.
- **Spikes are rare.** Balanced class weights help the models to notice spikes, but most warnings are still false alarms.
- **The best model is hard to explain.** The Random Forest caught the most spikes, but it combines 300 trees, so we cannot show a simple reason for each warning.
- **Other causes are missing.** Policy decisions, exchange rates, fuel shortages and weather are not in the data.
- **Estimated prices.** Part of the World Bank data is estimated, and prices are not adjusted for inflation.
- **Fewer wheat markets.** Only 45 of 129 remain after cleaning.
- **Our own spike definition.** We chose the top 10% of monthly increases. Another choice would give different results.

## 6.3 Next steps

We understand that this project is not finished. What we have now is a working first version. It can study past prices and point to markets that may have a problem, but it still needs improvement before people can depend on it. These are the things we plan to do next.

First, we want to add information about conflict. This is the biggest thing missing from our project. We plan to add records of conflict, road closures and fuel shortages next to the price data. We know this will not predict a war, but it can help the system react faster after something has happened and warn users that an area is not stable.

Second, we want to build the part that people will use. At the moment, the results are only in our notebooks. We plan to build an SMS service that sends a warning to the user's phone, and a simple dashboard that shows the markets, the prices and the reason for each warning. We will start small, with a few users and a few markets, and grow from there.

Third, we want to make the warnings better. The model still misses some price spikes and sometimes warns when nothing happens. We plan to ask users which warnings helped them and which did not, and use their answers to improve the system.

Fourth, we want to use more data. Prices also change because of rain, the exchange rate and general inflation. We plan to add this information so the model can see more than past prices. We also want to correct the units of the 84 wheat series we removed, so that we can use them again.

Fifth, we want to try more algorithms. We started with a Decision Tree because it is easy to understand, then tested regression, which did not improve the results, and then a Random Forest, which did. Next, we plan to test gradient boosting, and to look for a simple way to explain the warnings of the Random Forest, so that we could use it as the main model. We also want to test whether the system can warn people two or three months ahead, because one month is a short time to prepare.

Finally, we want to test the system with real users, such as a school, a cooperative or a food security office. Their experience will show us what works and what we still need to fix. Our goal is to turn this class project into a tool that can help people in Ethiopia prepare before food prices rise.
