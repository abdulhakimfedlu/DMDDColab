We understand that this project is not finished. What we have now is a working first version. It can study past prices and point to markets that may have a problem, but it still needs improvement before people can depend on it. These are the things we plan to do next.

First, we want to add information about conflict. This is the biggest thing missing from our project. We plan to add records of conflict, road closures and fuel shortages next to the price data. We know this will not predict a war, but it can help the system react faster after something has happened and warn users that an area is not stable.

Second, we want to build the part that people will use. At the moment, the results are only in our notebooks. We plan to build an SMS service that sends a warning to the user's phone, and a simple dashboard that shows the markets, the prices and the reason for each warning. We will start small, with a few users and a few markets, and grow from there.

Third, we want to make the warnings better. The model still misses some price spikes and sometimes warns when nothing happens. We plan to ask users which warnings helped them and which did not, and use their answers to improve the system.

Fourth, we want to use more data. Prices also change because of rain, the exchange rate and general inflation. We plan to add this information so the model can see more than past prices. We also want to correct the units of the 84 wheat series we removed, so that we can use them again.

Fifth, we want to try other models. We used one Decision Tree because it is easy to understand. Next, we plan to compare it with stronger models, such as random forest and gradient boosting, to see if they catch more spikes. We also want to test whether the system can warn people two or three months ahead, because one month is a short time to prepare.

Finally, we want to test the system with real users, such as a school, a cooperative or a food security office. Their experience will show us what works and what we still need to fix. Our goal is to turn this class project into a tool that can help people in Ethiopia prepare before food prices rise.