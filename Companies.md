#  Overview of a company

A company consists of a set of games it is responsible for, the people who have worked for it, as well as a handful of attributes to describe it. A company in the gaming industry can be considered a developer, a publisher or sometimes both. A company is not explicitly defined as a developer or publisher, but rather has two relationships in its model definition: developed games and published games. This makes it easier to accommodate companies that exercise development and publishing, rather than try to force them to adapt a label.

### Attributes of a Company
* **id**: The unique identifier
* **name**: Name of the company
* **image**: URL pointing to an image (such as a logo)
* **city**: City of residence
* **country**: Country of residence
* **brief**: Short description
* **date_founded**: A datetime representation of when the company was founded

### Company Relationships
* **people**: People that work or have worked for the company at some point
* **developed_games**: Games the company has developed
* **published_games**: Games the company has published