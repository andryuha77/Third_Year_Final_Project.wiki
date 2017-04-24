The main purpose of the program is to transfer a trading manual system into the program (EA) which will analyse the currency pair graph and also open and close trading positions. The advantages of EA compared to manual trading are that the program will be able to trade 24 hours per and day 5 days in a week and remove the trader's emotions part from the trading strategy.

The chosen **trading strategy** will be based on  [Turtle Strategy](http://www.investopedia.com/articles/trading/08/turtle-trading.asp) used by Richard Dennis in 1980 on stock market.

Turtles were taught very specifically how to implement a trend-following strategy. The idea is that the "trend is your friend," so you should buy on breaking out to the upside of trading ranges and sell short downside breakouts.

![](http://i.investopedia.com/inv/articles/site/AT-Turtle.gif)

Read more: Turtle Trading: A Market Legend | Investopedia http://www.investopedia.com/articles/trading/08/turtle-trading.asp#ixzz4YfFODRc2 

The strategy will by slightly different when applied to Forex market as it's faster and more changeable then indexes. Positions will be opened only for one two days (medium intraday trading).

**EA logic:**

At “checkTime” the “hoursRange” is measured, the condition for the opening position is performed if the price broke through the range at “breakdown” points, breakdown = “daysTocheck” previous days average / breakdown. To open positions it's also necessary that our range (channel) does not exceed a certain level - average / channelCoefficient (type of filter). 

The position closes at “closeAll” time of the next day, or by stoploss or takeProfits , which is considered using previous days “daysToCheck”. “daysToCheck” depends on the day of the week, in which we are trying to trade.
If MaxTrades = 2, both sets are used to open positions, if = 1 then only 1 trade is used per day.

All operations take place only at the opening of the next hour bar, including the arrangement of stop losses and take profits.
 

