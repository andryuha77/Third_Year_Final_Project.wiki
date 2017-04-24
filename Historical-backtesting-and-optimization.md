## Historical backtesting and optimization

The best thing about EAs and automatic trading is their ability to optimise and back test your code in historical data to see how it will roughly perform in the future.

**[Backtesting](https://en.wikipedia.org/wiki/Backtesting)** is a term used in oceanography, meteorology and the financial industry to refer to testing a predictive model using existing historic data. Backtesting is a kind of retrodiction, and a special type of cross-validation applied to time series data.

The MT4 Strategy Tester is a useful tool directly included in Metatrader 4 to test Expert Advisor with historical data. It helps to optimize your EA’s performance to the maximum.

There is many [tutorials](https://quivofx.com/school/metatrader-4-strategy-tester/) which help to start the back-test for your EA.

So after creating my EA I did the first back-test on EUR/USD currency pair starting from 1999 using some random values for my external variables. You can see the result in the picture below:

 ![](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/FirstTesterGraphWithoutStops.gif?raw=true)
The great thing was that the result was positive: more than 2000 trades since 1999 and some profit with the smallest lot size (0.01), but with very large drawdowns.

To get better results I planned to optimise my EA using Amazon free instance server but the space of its hard drive was too small. To download all EUR/USD rates it requires around 10 GB, so I had to do it on my home desktop and optimisation took about 24 hours as it runs a thousand times over historical data to find the best values for EA variables. 
After the optimisation I got much better results. The picture below with always the same 0.01 lot size:

 ![tryyyy](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/After_optimization.gif?raw=true)

And with Money management (atolotsize = true) when the lot size is calculated depending on account balance:

![](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/WithMM.gif?raw=true)

Preset file with optimized values for variables are included in my GitHub repository: [buyV_3_Fix.set](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/buyV_3_Fix.set)