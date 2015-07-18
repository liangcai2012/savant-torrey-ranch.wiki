## Data Sources:

tick data: download the data.tgz file to savant-torrey-ranch/out/  and unzip it(tar zxvf) 
sqlite: download the savant.db file to savant-torrey-ranch/out/
External: yahoo api
iposcoop: download iposcoop.csv (col 3: symbol, col 11: rating)


## Tools:
sqlite3
pandas
pyplot
zenhub for github


## Tasks:
See issues: 


## Tick data usage guide:
We have implemented two classes for tick data processing and analysis, both under ticker/ folder. The processor instances have a get_ticks method for reading csv format tick data into pandas data frame. To call the method one needs to pass the ticker symbol, start date, and end date for the data of interest (ticks are kept one file per day per market period). Optionally, one could specify the market period with the parameter 'hours', which by default is set to 'regular' (9:30am - 4pm). The last optional argument is 'parse_dates', which if set to True will trigger pandas to parse the datetime column in the data (this may cause the processing to slow down significantly). 
The analyzer objects are used to extract meaningful data from tick data stored in a pandas dataframe (as read by processors). To create an instance one needs to pass a dataframe object as an argument. Currently the following methods are supported:
get_opening_price()
get_closing_price()
get_first_trade_time()
get_high_price()
get_low_price()
get_high_percent_change()
get_low_percent_change()
get_volume()




## IPO Open price excess in N days
```
# not including the first day:
1     649
-1     172
 2      32
 4      20
 3      17
 6      12
 7      12
 5      10
 11      9
 8       8
 10      8
 14      7
 16      7
 12      6
 13      5
 15      4
 17      4
 18      4
 9       3
 19      1
 22      1
dtype: int64 
```

```
# including the first day
 0     925
-1      28
 1      14
 4       6
 2       3
 15      2
 7       2
 6       2
 16      1
 14      1
 13      1
 12      1
 10      1
 18      1
 8       1
 3       1
 9       1
dtype: int64
```
```
# days to execcess 5% of open price
 0     436
-1     281
 1      75
 2      34
 3      17
 4      15
 5      15
 13     13
 7      13
 9      10
 6      10
 10      9
 12      9
 8       9
 18      8
 15      8
 17      7
 16      6
 11      5
 14      4
 19      3
 20      3
 21      1
dtype: int64
```