# Overview of a Game
Games can be viewed in detail that are associated with the companies and people that created them. The model consists of attributes to describe a few properties of a game, in addition to the metacritic ratings corresponding to each platform release.

### Attributes
* **id**: The unique identifier
* **name**: Name of the company
* **image**: URL pointing to an image (such as a logo)
* **city**: City of residence
* **country**: Country of residence
* **brief**: Short description
* **date_founded**: A datetime representation of when the company was founded

### Relationships
* **platforms**: A collection of platforms the game appears on
* **ratings**: A collection of metacritic ratings for the game