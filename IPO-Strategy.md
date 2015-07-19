## Data Sources
```
tick data: download the data.tgz file to savant-torrey-ranch/out/  and unzip it(tar zxvf) 
sqlite: download the savant.db file to savant-torrey-ranch/out/
External: yahoo api
iposcoop: download iposcoop.csv (col 3: symbol, col 11: rating)
```

## Tools
```
sqlite3
pandas
pyplot
zenhub for github
atapi http API (local server)
```

## Tasks
```
tasks are created on board. Once a task is taken, please move it to WIP(work in progress) board
When finish, please add comments on where the file is, and how to invoke the function (or examples) , then close the issue.


## API usage guides
### Tick data API
''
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




## IPO Open price excess i% in N days
```
exceed by 0%
 0    925
-1     42
 1     14
 4      6
 2      3
 3      1
dtype: int64
exceed by 1%
 0    819
-1    111
 1     31
 4     13
 2     12
 3      5
dtype: int64
exceed by 2%
 0    694
-1    199
 1     49
 2     21
 4     17
 3     11
dtype: int64
exceed by 3%
 0    574
-1    293
 1     64
 2     26
 4     23
 3     11
dtype: int64
exceed by 4%
 0    500
-1    358
 1     72
 2     29
 4     20
 3     12
dtype: int64
exceed by 5%
 0    436
-1    414
 1     75
 2     34
 3     17
 4     15
dtype: int64
```