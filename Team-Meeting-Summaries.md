# **FIRST MEETING SUMMARY (2-5-20):**

_Harrison Inocencio_

For this project, the primary goal is generating a web-based probability calculator for financial options.
There are four separate types of operations that the calculator must be able to perform (an additional two will come later after these first four).
The formulas for all four of these operations are documented in some spreadsheets that we will be receiving as input. The individual parameters for each of these
formulas are well documented in a power point presentation that we will also be receiving later.
All the data that we need can be grabbed from a database server that the guys at Fishback already have set up.
(this excludes current price, which we will have to grab through the yahoo API). We will also receive a preset web space
we can use for the web page. We will receive credentials for these two servers later on.
Once database parameters have been retrieved, and the appropriate input has been grabbed from the user, the end product that
the webpage will actually display is a bell curve graph of the data, as well as the values for "probability above" and "probability below".
Additional info:
* The database server is running a flavor of mySQL called Percona 
* We will be using AWS Code Commit rather than git as our VCS. 
* We will be working closely with our two POC's James H. and Brian C. (who have both been added to the slack.) In particular, these guys are experts with the databases we will be using, so we can ask them for assistance in anything regarding that.
* The web front-end is a little more flexible as far as tools we can use, but we were recommended to look into hicharts, which is a javascript library for graphs. 
* General idea was simple is better. 
* We will be meeting with our customers every two weeks, and we have a general completion goal of mid-April, to allow for enough time for Don to check the math and for us to debug/polish. 

_Going Forward:_
In the immediate future we will focus on planning and mapping out our milestones onto the calendar. By the end of this process we should have a goal set for every week or two weeks ahead of time.

# **MEETING FOR PROJECT PLAN (2-14-20):**

_Luke Ritchie_

Tentative roles that we discussed at the meeting. This is obviously all subject to change, especially if people have preferences or desired learning opportunities. I think everyone is open for whatever and nothing will be too difficult to learn or implement as far as I can tell, so it might even be possible we all work on each portion if we divide work well and pair program.

## _Backend:_

Ben, Tyler: database communication and data modeling 

Luke: HTTP endpoints and API structure

## _Frontend:_

Morgan: front end structure and API connections

Harrison: Front end styling and structure, data management

Rob: Front end styling, graphs, and calculations

# **CODING ASSIGNMENT RETROSPECTIVE (4-22-20):** 
#### Attendees
- Luke Ritchie: Host
- Ben Fugate
- Tyler Dishman
- Morgan Martin
- Robert Wheaton

### Topics
- **Current Progress Report**
- **Work still needed**
- **Problems encountered**
- **Presentation Review**
- **Test Plan**
- **Final Presentation preparation**

#### Current Progress Report
- API lognormal is implemented
- API is ready for frontend connection
- Frontend uses local mock data
- Frontend is ready for backend connection
- DB Wrapper connected to proper database now, troubleshooting queries
- Exceeding Target Price has been cut according to James

#### Work Still Needed
- Axios connections to API
- Price Options/Delta
- Cleanup Codebase
- Comment Code
- Write Tests

#### Problems Encountered
- Incorrect DB information
- Code complexity
- Query formatting
- Datetime conversions

#### Presentation Review
- Too much review of architecture
- Needs better justification for why our project is important
- Demo should include backend for final presentation
- Better flow of speakers, we should rehearse

#### Test Plan
- Write unit tests for major functions
- Make sure code is clean and readable
- 'Manual' Integration tests

#### Final Presentation Preparation
- Meeting Saturday at 3PM for integration/merge
- Determine time to rehearse final presentation
- Add Postman API demo

