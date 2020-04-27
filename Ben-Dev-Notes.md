Benjamin Fugate
CS499 Spring 2020

Word counts
* Project plan (metrics): 168
* Ethics Essay: 855
* Architecture Assignment: 270
* Configuration management and Github: 356
* Senior survey: 1407
* This page: 250

Database Wrapper Queries 4-18-2020
I reached out to James and Brian regarding SQL queries to get the following items...
* Current stock price given a ticker symbol
* Current volatility given a ticker symbol
* Stock option prices for entered expiry
* Stock option deltas for entered expiry
James sent me back three queries which should cover these bases, and let the API get the information it needs to send the front end the requested information to present a result.

Database Access Issues 4-19-20
After getting the queries yesterday, I noticed that none of the tables we needed were in the databases we had access to. I reached back out to James and he noticed that the correct database with the needed information's read access had not been granted to our webspace account. This was corrected a couple hours later and the queries have been successfully run on the PhpMyAdmin portal.

Database Queries From Python 4-20-2020
I spent some time today getting the code I had been writing locally pushed onto the webspace, and getting it correctly connected to the database. After fighting with some syntax issues, I was finally able to get the queries running on the remote machine. With this now working, we can successfully access and grab database information from our python code. With this huge obstacle behind us we should be able to quickly finish putting together the database wrapper with the rest of the SQL queries provided by James a couple days ago.

Options based price and Options based delta 4-25-2020
Today I finished up the database_wrapper.py, including the comments as well. This file now is able to successfully able to query the database and get all the information it needs for the API to finish its calculations and communicating with the front end. Basically the options_based_pricing function calls a much larger query than the log-normal one, so it took a little more work to get going. It goes through the huge query separating everything by Put or Call, and then stores it in a list. Then we get the current price for the stock we are querying, and we are able to add this all to a big dict. Once its a dict, its usable for the API it can be accessed by whatever else that info may by needed for.
The options based delta function is very similar. It calls a very similar query and from there it is able to separate the calls and puts just like options based pricing is able to. The main difference with this function is that this one also adds the delta result, so that is also sent back to the API in a very similarly created dict as the one aforementioned.
The only change that could be made right now is that the query that is used to get the current_stock_price could be moved to its own function, but at the same time that could also require another ping so its also worth considering just leaving everything as it is in their own statements and letting them run sequentially.

Now the only part left should be connecting the front end to the back end API, so that the results shown on the front end reflect true data from the database.

4-27-2020
One more edit was made to the database wrapper. The options based pricing and options based delta functions returned the price of the options in a list like they were supposed to, but they did not return the true current price of the stock on that day. To get around this issue, the log normal query returns the current price on the date provided, so this query was just used twice more in these two functions. This way the price can still be gotten, and we don't have to write any new huge queries that could potentially break what is otherwise a functioning query statement. With this edit in place, the API doesn't even need to send any extra parameters - the wrapper can use the information it already has to execute this query and return the current price.