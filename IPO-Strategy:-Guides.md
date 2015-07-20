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
```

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




