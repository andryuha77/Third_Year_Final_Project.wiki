## Coding design and functions explanations


Like in any program I had to come up with a number of variables for my trading strategy, many of them were added and removed during development. The full list of variables and explanations for them can be found in my [mq4 file](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/Andreis_Project_V1.mq4)

 ### *Functions used in program:* 

* init() ,  deinit()

In case the symbol or time frame of a chart, to which the Expert Advisor is attached, changes, Expert Advisors are not loaded or unloaded.

 * void start()
Main function of EA which call other functions.

https://book.mql4.com/programm/execution

* void DefineLevels()

This is one of the most important functions in Expert Advisor as it defines virtual channels for trading system. Visualisation example for better understanding provided in the picture below.

![](https://preview.ibb.co/f5yfMF/forex.png)

Two levels of the channels will be defined by DefineLevels() function, if the price crosses one level - one trading position will be opened, if the second level is broken then the second position will be opened.

To define levels for the channel, I used the average of High[] (Series of arrays that contain the highest prices of each bar of the current chart ) for a specific number of days.

The size of profit and loss is also calculated in this function by dividing the average by Profit and Loss coefficient. 

* void Opening(int n)

This function sends an actual open position request to the server and is called by the start() function if the set of conditions equal to true, such as: time to trade, day to trade and if the actual price penetrates the channel.

* void UseStops(int n)

Also called by start(), checks if the order belongs to this EA, checks profit or lost size and sends close request if needed. 

* void Closetime(int n)
   
This function closes orders at a specific time on the next day after the order was opened.

* TrailingStop()

The function was adapted from parabolic EA //http://www.forexsystems.ru/showthread.php?t=5495 , this function can drag stop loss automatically with increased profit position.

* LotSizeCounting()

This function is responsible for automatic lot size calculation. If autolot is set to true, the user can set up lot size for each 1000 USD of free equity, if autolot set to false lot size will be always the same. It  also includes functionality to double lot size in any of the week days.