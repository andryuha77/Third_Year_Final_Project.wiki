To demonstrate the EA on real time trading I had to install it on [Windows Server 2012 R2 Amazon EC2.](https://aws.amazon.com/windows/products/ec2/server2012r2/) as it needs to be running 24 hours 5 days per week. I had running instance on American server but it was to far from european servers of Alpari broker wich demo account I use for demonstration purpose that results on large ping (150-200ms) and unstable connection, so I to install new instance located in UK and got perfect ping only 3ms.

Performance of the EA  can be monitored by logging to my demonstration account used for testing, opened in [Alpari ](http://alpari.com/?partner_id=81675)

 * Account number: 29589598
 * investor password: Andryuha77 
 * Server: Alpari-Pro.ECN-Demo

or by Independent Monitoring of the Account on [Myfxbook](https://www.myfxbook.com/members/andryuha77/project/2044922)
 
### How to run EA independently
To use EA it must be installed on MT4 platform which can be downloaded from [Alpari ](http://alpari.com/en/platforms/?partner_id=81675) or from any other of hundreds brokers supporting MT4 or simply downloaded from my GitHub: [Alpari_MT_4.zip](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/Alpari_MT_4.zip)

1. Unzip folder and run terminal.exe file (program may automatically updates and restarts)

1. Select Alpari-Pro.ECN-Demo server and follow the steps to open demo account

1. Allow automatic trading in tools\options\experts Advisors 

1. Download EA [Andreis_Project_V1.mq4](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/Andreis_Project_V1.mq4) and place it in C:\Users\......\AppData\Roaming\MetaQuotes\Terminal\.......................\MQL4\Experts

1. Restart MT4 or right click on Expert Advisors in Navigator window and Refresh

1. Drag and drop fileAndreis_Project_V1 EA on EUR/USD graph

1. Dowload [buyV_3_Fix.set](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/buyV_3_Fix.set)

1. In appearing Expert window select "Inputs" click "Load" and select previously downloaded [buyV_3_Fix.set](https://github.com/andryuha77/Third_Year_Final_Project/blob/master/buyV_3_Fix.set) file

1. **Change EUR/USD time frame to 1H** (expert will not work on any other timeframes)

1. Make sure experts smiley face appearing in top right corner of the graph 

Happy trading and remember forex is risky market don't invest funds if you can't afford to lose them.  