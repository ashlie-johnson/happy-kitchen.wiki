### Must-haves
* Database; each entry is a recipe
* Use kitchenOwl recipe scraper
* Database functionality:
   * custom tags, filters based on tags
   * ~~maybe postgreSQL or cloud firestore noSQL?~~
* Website is smooth and simple
* ability to collaborate on same recipe database--user login? do we need multiple databases? does kyle want his own?

### Nice to haves
* google oauth

### Basic organization
React, MongoDB, Express, Node.js, javascript
view, controller (don't need model because using mongo)
use swagger api cuz self-documenting is cool
possible organization of database--
* 1 cluster
   * 1 database
      * each user gets a collection of their recipes in the database

## Plan of action
1. do react research, download it
2. figure out folder structure in github
3. skeleton database--structure
4. swagger api
5. design frontend
    design mobile view first, then expand to large view
6. figure out collaboration--joint account so can access same collection?