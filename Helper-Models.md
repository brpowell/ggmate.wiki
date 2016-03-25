# Rating
A rating consists of a platform, game and the score associated with them.

### Attributes

* **id**: Unique identifier
* **game_id**: ID of a game
* **platform_id**: ID of the platform of the game
* **metacritic**: Metacritic rating of the game/platform combination

# Platform
A platform is the system/console a game appears on

### Attributes

* **id**: Unique identifier
* **name**: Name of the platform
* **short**: A short name or acronym for representing the platform

### Relationships
* **ratings**: Ratings associated with the platform