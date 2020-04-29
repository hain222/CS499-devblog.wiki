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
First thing to add was proper styling for the homepage to do this we used the library Material UI which is design library that comes with built in react components for styling. With this we created a topbar component and style the page to have better looking links. These links dynamically make form pages. The next thing implemented were 
### Added forms and Highcharts for Don demo (3/8-3/14)

### Added