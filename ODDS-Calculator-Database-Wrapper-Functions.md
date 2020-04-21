# Database Wrapper
This file contains information pertinent to the database wrapper, which contains the functions which access the ODDS database and makes queries. It contains a basic overview of how each function works, how it can be used, and what types of information it returns.

#

## Lognormal Distribution
### Input
- No user input is required

### Requirements
- Ticker symbol
- Target date

### Outputs
- Ticker price
- Ticker volatility

#### Function operation
When the lognormal_dist function is called from the database_wrapper.py file, one database query is made. It requires two parameters to run the query - a ticker symbol and a date. The query is designed to only output one result. This result will contain a few things about the stock on the date specified, including the ticker price as well as the ticker volatility. This information is collected from the query, and is then returned out of the function in an array.

#### Data returned
Data format: `[ticker_price, ticker_volatility]`

#

## Options Based Pricing
### Input
- No user input is required

### Requirements
- Ticker symbol
- Target date
- Expiry date

### Outputs
- Ticker price
- Ticker option prices

#### Function operation
This function takes three parameters. The first would be the ticker symbol which we are interested in collecting information on. The second is the current date, or alternatively a target date which a user would want to be used instead to see information on. The third and final parameter is the expiry date. The sql query in this section is able to collect many rows of ticker price information for the database wrapper to process and return. Once we process the returned rows and collect the stock price and option price, we return this information.

#### Data returned
Data format: `[ticker_price, ticker_option_price]`

#

## Options Based Delta
### Input
- Ticker
- Target Price
- Current Date -Target/Option-Expiration Date

### Requirements
- Current Stock Price
- Options Deltas for the Entered Expiry

### Outputs
- Probability Below
- Probability Above

#### Function operation
This function takes three parameters. The first would be the ticker symbol which we are interested in collecting information on. The second is the current date, or alternatively a target date which a user would want to be used instead to see information on. The third and final parameter is the expiry date. The sql query in this section is able to collect many rows of ticker price information for the database wrapper to process and return. Once we process the returned rows and collect the stock price and option price, we return this information. Results will show Probability Above and Below.

#### Data returned
Data format: `[ticker_price, ticker_option_price]`


## Exceed Target Price
### Input
- Ticker
- Target Price
- Volatility
- Current Date - Target Date
### Requirements
- Current Stock Price
- Trading Days
- Split Adjusted Historical Stock Data > Observation Count + Trading Days

### Outputs
- Probability ever going below Target
- Probability never going below Target

#### Function operation
This function takes five parameters. The first would be the ticker symbol which we are interested in collecting information on. The second is the current date, or alternatively a target date which a user would want to be used instead to see information on. The third parameter is the expiry date. The sql query in this section is able to collect many rows of ticker price information for the database wrapper to process and return. The fourth is Observation Count for how many days we want to see probability for. The final input is chart preference which can be described as 
adjusting curve by mean or by assuming mean of 0.
Once we process the returned rows and collect the stock price and option price, we return this information.

#### Data returned
Data format: `[ticker_price, ticker_option_price]`