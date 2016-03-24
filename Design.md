To expose our RESTful web API, we will most likely use our base URL/API. The API will only allow HTTP GET requests. It will not allow the other CRUD operations of create, update, or delete. The Docker server on which our site resides will also have settings that set a limit on a certain number of requests to the API. We will allow the site to make HTTP requests to our site and request games by title, genre, franchise, platform, and a range of release dates. The API can be leveraged to retrieve company information such as headquarters, date founded, address, website, and most importantly, games developed or published. The last of the three major pillars of content is “person”. Making an API call to baseurl/API/person allows the user to look up a person, a brief bio about them, and what games that person has contributed to.

The database design of this project uses three major tables to reflect our three main pillars of content. The three tables are company, game, and person. 

A game has a many to many relationship with company because a game can have multiple companies that contributed to the game. For example, Bungie (the developing studio) and Microsoft (the publisher) both had roles in the creation and distribution of Halo. Companies can create many games so this is why game and company have a many to many relationship.

Game and person also have a many to many relationship. A game has many people who contribute such as graphic artists and developers, and a person can have a role in the creation of multiple games. For instance, Shigeru Miyamoto has a role in Super Smash Bros. and Mario Kart. 

Finally, the person table and the company table also have a many to many relationship. A person is associated with the companies he or she has worked for and a company can have many people.

![](http://yuml.me/11382405)