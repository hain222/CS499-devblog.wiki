> This page is returned by the '/calculations/' route on the API
# Calculations
This file contains information pertinant to the blueprint containing all routes for calculating probabilities and distributions for the frontend. It contains a basic overview of how each route works, how it can be accessed, what types of calls it accepts, and how it communicates with the database.

#

## Home Route
### Input
- Anything (does not process input)
### Requirements
- None
### Outputs
- This Readme

### Calling the route
#### Endpoint: '/calculations/'
#### Method: any
#### Database calls
None
#### Data returned
This readme

#

## Normal Distribution
### Input
- Ticker
- Target Price
- Current Date - Target Date

### Requirements
- Current Stock Price
- Volatility
- Trading Days in date range

### Outputs
- Probabilities of being below/above target price and its probability distribution

### Calling the route
#### Endpoint: '/calculations/normal'
#### Method: Post
Data format: 
`{"ticker": "string",
  "target_price": int,
  "current_date": "string",
  "target_date": "string"}`

#### Database calls
Uses ticker to access current stock price and current volatility

#### Data returned
Data format: `{'current_price': double, 'price_curve': doubles array, 'target_prices': doubles array, 'cummulative_normal': doubles array}`  

Optional data returned: `{'error': boolean, 'error_contents': string}`

#

## Option Prices
### Input
- Ticker
- Target Price
- Current Date - Target Date / Option-Expiration Date

### Requirements
- Current Stock Price
- Option Prices for the Entered Expiry
  

### Outputs
- Current Price
- Probability of falling below
- Probability of rising above
- Cummulative probability of percent changes in stock prices

### Calling the route
#### Endpoint: 'calculations/option_price'
#### Method: Post
Data format: 
`{"ticker": "string",
  "target_price": int,
  "current_date": "string",
  "target_date": "string"}`

#### Database calls
Uses ticker to access current stock price and option prices for entered expiry

#### Data returned
Data format: `{'current_price': double, 'above_probability': double, 'below_probability': double, 'probability_curve': doubles array, 'x_axis': doubles array, 'options_price': doubles array}`

Optional data returned: `{'error': boolean, 'error_contents': string}`

#

## Option Delta
### Input
- Ticker
- Target Price
- Current Date - Target Date / Option-Expiration Date

### Requirements
- Current Stock Price
- Option Deltas for the Entered Expiry
  

### Outputs
- Current Price
- Probability of falling below
- Probability of rising above
- Cummulative probability of percent changes in stock prices

### Calling the route
#### Endpoint: 'calculations/option_delta'
#### Method: Post
Data format: 
`{"ticker": "string",
  "target_price": int,
  "current_date": "string",
  "target_date": "string"}`

#### Database calls
Uses ticker to access current stock price and option deltas for entered expiry

#### Data returned
Data format: `{'current_price': double, 'above_probability': double, 'below_probability': double, 'probability_curve': doubles array, 'x_axis': doubles array, 'options_delta': doubles array}`

Optional data returned: `{'error': boolean, 'error_contents': string}`