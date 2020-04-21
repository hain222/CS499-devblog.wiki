# ODDS Calculation Website Test Plan

## Unit Testing
Unit Tests will be required for each:
- Calculation route
- API Home route
- Logger Function
- DB Wrapper function
- Frontend wrapper function
- Frontend Form submissions

#### Calculation Routes
- processes request data correctly
- calls DB wrapper correctly
- properly formats return data

#### API Home Routes
- returns properly formatted data
- handles 404 errors

#### Logger functions
- each function outputs properly formatted input

#### DB Wrapper functions
- Properly calls the database connection
- Passes formatted sql statements to database connection
- Properly formats the results and returns the results

#### Frontend Wrapper functions
- Properly formats inputs for backend
- Properly sends information to backend for calculations


#### Frontend Form Submissions
- Links direct to the correct calculation page
- Properly displays graphs for results

#### Frontend Input Acceptance
- Accepts admissible inputs to be wrapped
- Properly handles inadmissible inputs with error messages

## Integration Testing
Integration tests will be implemented on the following architecture components:
#### DB Wrapper -> API
- Wrapper calls return the correct information to the API
- Wrapper results are processed correctly by the API

#### Logger -> API
- API correctly calls the logger
- Logger generates files as needed


#### Frontend Wrapper -> Frontend Form

#### Frontend Wrapper can query API
- Each route on the API returns results to the frontend
- Each frontend call is processable by the API

#### DB Wrapper can connect to Database
- Connections can be created
- Connections can be closed
- SQL queries can be made

## System Testing
- System testing will be done on the server, calculating the time each calculation takes to determine how many users can be maintained at once. API should be able to efficiently support more than 30 users. 
- The frontend will be tested on all Chrome-based browsers and Firefox. Both browsers should be supported.
## User Experience Testing
UX testing will be left to the Fishback team to approve.

## Acceptance Metrics
- All Unit Tests pass
- >50% Code coverage on backend
- All Integration tests pass
- All system tests pass
- User Experience/Design is approved 

