## Coding design and functions explanations


Like in any program I had to come up with number of variables for my trading strategy, many of them were added and removed during development, full list of variables and explanations for them can be found in my [mq4 file](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/Andreis_Project_V1.mq4)

 ### *Functions used in program:* 

* init() ,  deinit()

In case the symbol or time frame of a chart, to which the Expert Advisor is attached, changes, Expert Advisors are not loaded or unloaded.

 * void start()
Main function of EA which call other functions.

https://book.mql4.com/programm/execution

* void DefineLevels()

This is one of most important functions in Expert Advisor as it defines virtual channels for trading system. Visualisation example for better understanding provided in picture below.

![](https://preview.ibb.co/f5yfMF/forex.png)

Two levels channels will be defined by DefineLevels() function, if price cross one level - one trading position will be opened if second level broken, second position will be opened.

To define levels for channel I use average of High[] (Series array that contains the highest prices of each bar of the current chart ) for specific number of days.

Size of profit and loss also calculated in this function by dividing average by Profit and Loss coefficient. 

* void Opening(int n)

This function sending actual open position request to server and get called by start() function if set of conditions equal to true such as time to trade, day to trade and if actual price penetrate the channel.

* void UseStops(int n)

Also called by start(), checks if order belongs to this EA, checks profit or lost size and sends close request if needed. 

* void Closetime(int n)
   
This function close orders at specific time on the next day after order was opened.

* TrailingStop()

Function was adapted from parabolic EA //http://www.forexsystems.ru/showthread.php?t=5495 this function can drag stop loss automatically with increased profit position.

* LotSizeCounting()

This function responsible for automatic  lot size calculation, if autolot set to true user can set up lot size for each 1000 USD of free equity, if autolot set to false lot size will be alway same. Included functionality to double lote size in any of the week days.