## API Endpoints

### users

* ```GET    api/users``` - returns info for the user search feature
* ```POST   api/users``` - signup

### posts

* ```GET    api/posts``` - get all posts
* ```POST   api/posts``` - create a new post
* ```DELETE api/posts``` - delete a post
* ```PATCH  api/posts``` - update a post

### comments

* ```GET    api/comments``` - get all comments
* ```POST   api/comments``` - create a new comment
* ```DELETE api/comments``` - delete a comment
* ```PATCH  api/comments``` - update a comment

### collections

* ```GET    api/collections``` - get all collections
* ```POST   api/collections``` - create a new collection
* ```DELETE api/collections``` - delete a comment
* ```PATCH  api/collections``` - update a comment

## Backend Routes

* ```GET /posts/:postname``` - get show page for product

## Frontend Routes

### Main routes and auth

* ```/```                      - home page: lists all posts
* ```/login```
* ```/signup```
* ```/auth/facebook?origin=%2f``` - log in with facebook
* ```/auth/twitter?origin=%2f```  - log in with twitter
* ```/auth/angellist?origin=%2f``` - log in with angellist

### User routes

* ```/:username```             - user profile page - display user liked products
* ```/:username/submitted```   - user profile page - display user submitted products
* ```/:username/made```        - user profile page - display user made products
* ```/:username/topics```      - user profile page - display user made topics
* ```/:username/collections``` - uper profile page - display user made collections
* ```/:username/followed_collections```   - uper profile page - display user followed collections

### Post routes

* ```/posts```                 - redirects to ```/```
* ```/posts/:postname```       - opens modal for a product
* ```/posts/:postname#comment-:comment_id``` - redirects to comment location on post discussion modal

### Search routes

* ```/search?q=:query_string``` - search feature: all results (i.e. top)
* ```/search/posts?q=:query_string``` - search feature: filter by product
* ```/search/collections?q=:query_string``` - search feature: filter by collection
* ```/search/topics?q=:query_string``` - search feature: filter by topic
* ```/search/userss?q=:query_string``` - search feature: filter by user

### Topics routes (bonus - tags)

* ```/topics```                - all topics index
* ```/topics/:topic_name```    - post index filtered by topic
* ```/yours/customize```       - customize topic subscription/userfeed
* ```/topics/:topic_name?subtopic=:id``` - further filter topic index by subtopic

### Collection routes (bonus - playlists)

* ```/e/:collection_name``` - a single collection: index of products in the collection
