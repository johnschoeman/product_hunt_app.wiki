## API Endpoints

### users

* ```GET    api/users``` - returns info for the user search feature
* ```GET    api/users/:id``` - returns a given user
* ```POST   api/users``` - signup

### posts

* ```GET    api/posts``` - get all posts
* ```GET api/posts/:id``` - get single post
* ```POST   api/posts``` - create a new post
* ```DELETE api/posts/:id``` - delete a post
* ```PATCH  api/posts/:id``` - update a post

### comments

* ```POST   api/comments``` - create a new comment
* ```DELETE api/comments/:id``` - delete a comment
* ```PATCH  api/comments/:id``` - update a comment

### collections

* ```POST   api/collections``` - create a new collection
* ```DELETE api/collections/:id``` - delete a collection
* ```PATCH  api/collections/:id``` - update a collection

## Backend Routes

* ```GET /posts/:postname``` - get show page for product (very optional)

## Frontend Routes

### Main routes and auth

* ```/```                      - home page: lists all posts

### Session Based Auth
* ```/login```
* ```/signup```

### OAuth routes (very optional)
* ```/auth/facebook?origin=%2f``` - log in with facebook
* ```/auth/twitter?origin=%2f```  - log in with twitter
* ```/auth/angellist?origin=%2f``` - log in with angellist

### User routes

* ```/users/:username```             - user profile page - display user liked products
* ```/:username/submitted```   - user profile page - display user submitted products
* ```/:username/made```        - user profile page - display user made products
* ```/:username/topics```      - user profile page - display user made topics
* ```/:username/collections``` - uper profile page - display user made collections
* ```/:username/followed_collections```   - uper profile page - display user followed collections

### Post routes

* ```/posts```                 - redirects to ```/```
* ```/posts/:postname```       - opens modal for a product
* ```/posts/:postname#comment-:comment_id``` - redirects to comment location on post discussion modal (anchor tag optional)

### Search routes

* ```/search?q=:query_string``` - search feature: all results (i.e. top)
* ```/search/posts?q=:query_string``` - search feature: filter by product
* ```/search/collections?q=:query_string``` - search feature: filter by collection
* ```/search/topics?q=:query_string``` - search feature: filter by topic
* ```/search/users?q=:query_string``` - search feature: filter by user

### Topics routes (bonus - tags)

* ```/topics```                - all topics index
* ```/topics/:topic_name```    - post index filtered by topic
* ```/yours/customize```       - customize topic subscription/userfeed
* ```/topics/:topic_name?subtopic=:id``` - further filter topic index by subtopic

### Collection routes (bonus - playlists)

* ```/e/:collection_name``` - a single collection: index of products in the collection
