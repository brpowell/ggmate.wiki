## Front End
The front-end technologies we will be using include CSS, Bootstrap, Javascript, and AngularJS. Cascading style sheets are used to cleanly handle formatting, placement, and fonts. Bootstrap is a front end framework used to make pages dynamic and responsive. It makes organization easier. Javascript is a front end language used to do logic in the front end such as handle user inputs and trigger events. AngularJS is a JavaScript library that gives the ability to create very dynamic, interactive webpages that give a great user experience. 

## Back End
In the database layer, we will use SQLAlchemy which is an Object Relational Mapper that essentially turns tables into objects that we can use in the logic layer of our web application. The other half of our data layer is PostgreSQL which is simply an open sourced structured query language that handles databases. The backend of our app uses Python and Flask, an open source, Python based web framework that helps us do things such as routing.

## External Data Sources
We used an API called GiantBomb to extract information about video games, people, and companies. The API is found here http://www.giantbomb.com/api/. We made many HTTP requests to the API to gather information to create our 9 static HTML pages and to later populate our database to create our dynamic grids and info pages. We will also use Metacritic's API to give game ratings. To gather this information, we used Python code. If we need to do additional data scraping in the future of the project, we will use a tool called import.io. 

APIary is a tool we used to document and outline the RESTful web API that ggmate.me will provide to developers.