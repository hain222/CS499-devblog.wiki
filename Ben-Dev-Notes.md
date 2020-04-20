Benjamin Fugate
CS499 Spring 2020

Word counts
* Project plan (metrics): 168
* Ethics Essay: 855
* Architecture Assignment: 270
* Configuration management and Github: 356
* Senior survey: 1407
* This page: 250
* Code: TBD
* Presentations make up the rest of my word count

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