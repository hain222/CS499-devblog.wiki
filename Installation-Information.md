# Setting Up the ODDS Calculator
This document will walk through setting up the ODDS Calculator application.

## Frontend
1. In order to access the webpage for the ODDS calculator you must clone the repo.
`git clone [repository url]`

2. You must have Node.js and npm installed.
`node --version`
`npm --version`

3. Install dependant packages for npm.
`cd uksp2020b\frontend\odds-frontend-app`
`npm install`

4. Run the server for the webpage.
`npm start`

5. Go to your internet browser and go to your locally hosted address.
`localhost:3000`

## Backend
1. In order to run the ODDS Calculator, first clone the github repo onto the server with the database you would like to use. 
`git clone [repository url]`

>The API must run on the same server the database is located on for security reasons.

2. Ensure Python 3 and Pip 3 are installed. (Pip 3 should come with Python 3)
`python --version`
`pip --version`

3. Install necessary server requirements.
`cd uksp2020b\BackEnd`
`pip install -r requirements.txt`

4. Run the server.
`flask run`
