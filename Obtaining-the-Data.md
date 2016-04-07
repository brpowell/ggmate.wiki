# GiantBomb
### Pulling
GiantBomb (GB) is an incredibly extensive video game database that we were able to obtain data from. GB has way more models than we needed. We only needed games, companies and people. However they assisted with the platform helper model as well by providing their full names and abbreviations. The trouble we ran into while pulling data was that the site only allows 150 requests per hour with a key, and our dataset is pretty large...luckily GiantBomb lets you requests a list of games in result sets of 100, meaning about 150,000 games per hour. There was about 500,000 games to obtain, so you'd think this could be achieved in about three and a half hours. Unfortunately the site gets suspicious of all the requests being made and blocks either the key or your network depending on how frequently your pulling. The challenge is apparent once you take into consideration the fact that we had to do this for companies and people, each large data sets of themselves. After awhile our keys and networks started getting temporarily banned, but finally we managed to aggregate all site data into people.json, companies.json, and games.json

### Parsing


# Metacritic
### Pulling
Metacritc does not have a public API for developers to use. We created a custom script to be able to request a page and strip data the data ourselves, which proved to be successful. Unfortunately Metacritic doesn't have ratings for nearly as many games as there are in our dataset, so many games will be lacking this attribute. This mostly pertains to legacy games such as those that were made in the early 90's and before.

### Parsing