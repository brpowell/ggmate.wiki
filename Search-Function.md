## Implementing Search

A simple yet effective way we implemented search was with a package called SQLAlchemy-Searchable. The only database that it supports at the moment is Postgres, which is why in phase 2 we switched over from MySQL. After installing the package we had to mark our models page as searchable (`make_searchable()` in models.py and created new columns for the models we want our search to provide results for. In the Game, Company and Person model we create a column called search_vector which is used to specify which column we want to be searchable. We specified the name field in the search vector. Updating the models means having to update the database scheme, which unfortunately meant reparsing and filling the db which took another hour to complete. Luckily we're able to export the SQL file for the db so we don't need to parse again.

## Using Search

Our search was designed to give results for games, companies and people all at the same time rather than specify the model before searching. This means if you search the word "jack" for instance, results may show all the models that match