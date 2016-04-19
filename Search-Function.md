## Implementing Search

A simple yet effective way we implemented search was with a package called SQLAlchemy-Searchable. The only database that it supports at the moment is Postgres, which is why in phase 2 we switched over from MySQL. After installing the package we had to mark our models page as searchable (`make_searchable()` in models.py) and create new columns for the models we want our search to provide results for. In the Game, Company and Person model we create a column called search_vector which is used to specify which column we want to be searchable. We specified the name field in the search vector. Updating the models means having to update the database scheme, which unfortunately meant reparsing and filling the db which took another hour to complete. Luckily we're able to export the SQL file for the db so we don't need to parse again.

## Using Search

Our search was designed to give results for games, companies and people all at the same time rather than specify the model before searching. This means if you search the word "jack" for instance, results may show games and people with jack in their name. The search results page will specify what kind of result it is. As an added bonus we added an "I'm feeling lucky" button to the search box as inspired by Google back in the day. The button will redirect the user to a random company/game/person page to jumpstart their surfing experience on the site. On the front-end side for the search function it works by first taking in the request from the user and sending it to our app.js which then makes an http get request and stores the search term into the parameter of the http request. Since our search is also an api call we wait until we receive the results, which is stored in a JSON file with each result having an id number and what type of data it is; game, company, or person. Given this we can create links to the pages and make the data we present in a separate search page linkable to the data. This in turn makes the search results more robust and more usable to the user.

###Example:
###Search: Legend of Zelda
###Results: Games, Companies, or People that are related to Legend of Zelda.

###Search: Star Wars
###Results: returns terms relating to stars and wars and just wars and just stars.