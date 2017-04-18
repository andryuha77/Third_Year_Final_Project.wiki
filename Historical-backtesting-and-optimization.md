## Historical backtesting and optimization

Best thing about EAs and automatic trading is ability to optimise and back test your code in historical data to see how it will roughly perform in future.

**[Backtesting](https://en.wikipedia.org/wiki/Backtesting)** is a term used in oceanography, meteorology and the financial industry to refer to testing a predictive model using existing historic data. Backtesting is a kind of retrodiction, and a special type of cross-validation applied to time series data.

 The MT4 Strategy Tester is a useful tools directly included in Metatrader 4 to test Expert Advisor with historical data. It helps to optimize your EA’s performance to the maximum.

There is many [tutorials](https://quivofx.com/school/metatrader-4-strategy-tester/) wich helps to start back-test your EA

So after creation my EA I did first backtest on EUR/USD currency pair starting from 1999 using some random values for my external variables. You can see result on picture below:

 ![](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/FirstTesterGraphWithoutStops.gif?raw=true)
Good thing that result was positive, more than 2000 trades since 1999 and some profit with smallest lot size (0.01), but with very large drawdowns.

To get better results I planned to optimise my EA using Amazon server but it has to small space of hard drive, on free instance, to download all EUR/USD rates as it takes around 10 GB, so I had to do it on my home desktop and optimization took about 24 hours as it runs thousand times over historical data to find best values for EA variables. 
After the optimisation I got much better results. Picture below with always same 0.01 lot size:

 ![tryyyy](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/After_optimization.gif?raw=true)

And with Money management (atolotsize = true) when lot size calculated depending on account balance:

![](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/WithMM.gif?raw=true)

Preset file with optimized values for variables included in my GitHub repository: [buyV_3_Fix.set](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/buyV_3_Fix.set)