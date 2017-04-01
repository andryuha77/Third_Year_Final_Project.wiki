**Development environment**
  
For developing project EA I used [MetaEditor](https://www.metatrader4.com/en/automated-trading/metaeditor) It is a convenient and versatile tool for developing Expert Advisors, custom indicators, scripts and libraries of any complexity which are then used in the platform. Ready-made applications automatically appear in MetaTrader 4 and can be launched immediately. MetaEditor recognizes various patterns of the language. It suggests tips on how to use functions and highlights various elements of the program source code. Thus, the editor enhances navigation in the source code of trading programs and speeds up the development process.

![](https://www.metatrader4.com/c/2/0/technical_indicator_in_metaeditor_en.jpg)

The built-in debugger and code profiler make the development much easier. The debugger finds and eliminates errors, while the profiler detects the slowest parts of the code and optimizes the program operation.
 ***

 **Coding design and functions explanations**


Like in any program I had to come up with number of variables for my trading strategy, many of them were added and removed during development, full list of variables and explanations for them can be found in my [mq4 file](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/Andreis_Project_V1.mq4)

 *Functions used in program:* 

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




