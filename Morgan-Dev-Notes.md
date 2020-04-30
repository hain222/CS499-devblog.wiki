# Morgan Martin Dev Notes

## FrontEnd Work

### Intital Structure and Homepage(2/23-2/29)
I created the initial react application. Then the structure of the application was created with the intention of organizing the files in a way to match our agreed upon structure. The file structure:
```
src
│   App.js
│   Index.js   
└───components
    │   Home.js
    │   TopBar.js
    └───common
        │   CommonForm.js
        │   DisplayResults.js
        |   FunctionComponent.js
        |   ListBoxComponent.js
        |   ListofProbabiltyFunctions.js
        |   stock.js
``` 
This will allow us to create a common Function component to create a factory pattern inside home page. The homepage was populated with a simple list html page and title with no styling. The links go to blank pages.
### Material UI setup and Forms (3/1 - 3/7)
First thing to add was proper styling for the homepage to do this we used the library Material UI which is design library that comes with built in react components for styling. With this we created a topbar component and style the page to have better looking links. These links dynamically make form pages. The next thing implemented were List of probability functions, which is just a file that houses JSON objects that stores what inputs are necessary for each of the forms. I also added way of changing the state into the App.js file to set the page to each of the types of forms or the homepages. Then I changed the links on the homepage to change the page state. Finally the commonform compoennet was created that would create a form based on the listofpropabiltyfunction chosen. To keep track of this the page state was also passed into the function component to identify which function was chosen for the common form. To make the form look nice each of the inputs was created with a textfield Material ui component. Next to keep track of the input fields and save them an input state hook was created in the function components. This housed a dynamic object that tracks each of probability functions input fields. This new state was propagated down to the common form. Then each input in the form added two new props. First the value prop was set to the the state object that corresponds with the input. Then an onchange function was added. This onchange function was created to be as modular as possible as it wasn't specific to each of the inputs but would take the target value and update the state. This allowed me to create default values. For the start date input of each form the javascript date object was created and converted to fit the input format. Today's date was used and defaulted in the list of probability functions object. 
### Added forms and Highcharts for Don demo (3/8-3/14) 
First feature that I added for the demo was the autofill ticker input. The first thing I needed since the back-end wasn't functioning yet was a list of all ticker's. I found a github page that has a JSON object that contains all stock tickers and company names for the NASDAQ and the S&P 500. This was a start, however it was a very large file to add to the frontend. Next I used the Autofill material ui component this has built in functionality to search through a list and autofill based on the value in the input. This JSON I found was perfect because it matched based on any value with in the object, so I could search company titles to find the ticker. I could also determine that ticker be the search results that shows and the identifier for each stock object. However I ran into a major issue of that the list of tickers was enormous and would slow down the application significantly to search through. 
### Added axios calls and wired to the backend for final demo

### Added form validation and database error handeling