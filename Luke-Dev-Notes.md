# Luke Ritchie Dev Notes
Lead API Developer

## API structure
The API is a basic Flask application that makes use of two classes to perform its work. It is divided into two main routes sections: '/' and '/calculations/'. '/' routes contain basic information, server info, db connection info, and logging help. '/calculations/' routes contain the computational logic for computing all ODDS calculations.

Both route sections' home routes return html files with basic rundowns of how their sub-routes work. These rundowns are posted in their own dev files.

### Logger Class
The logger class has the logic required to write to log files and create new ones as needed, marking them by day and time created. 

### DB Wrapper
The Database Wrapper contains all the logic for querying the ODDS database and returning necessary information to the ODDS calculations. 

## Quality of Life Additions
- The API will 404 to a help page that returns necessary information about API routes
- 