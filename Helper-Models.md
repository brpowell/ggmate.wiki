# Overview of a Rating
A rating consists of a platform, game and the score associated with them.

### Attributes

* **id**: Unique identifier
* **game_id**: ID of a game
* **platform_id**: ID of the platform of the game
* **metacritic**: Metacritic rating of the game/platform combination

### Relationships
* **game** (backref): The game the rating is for
* **platform** (backref): The platform the rating appears on

# Overview of a Platform
Platforms are "helper models" in the scheme. The reason for creating this model is to provide a way to abbreviate the name of a platform, have its full name, and view ratings for a specific platform. Also since a game can be released for multiple platforms, we can assign a platform to many games, and many platforms to one game instead of creating multiple Game objects for each platforms.

### Attributes

* **id**: The unique identifier
* **name**: Name of the company
* **short**: URL pointing to an image (such as a logo)

### Relationships
* **games** (backref): A collection of games the platform appears on
* **ratings**: A collection of metacritic ratings for the platform