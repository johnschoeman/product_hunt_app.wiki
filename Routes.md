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

## Frontend Routes

* ```/login```
* ```/signup```
* ```/:username``` - user profile page
* ```/topics``` - all posts index
* ```/topics/:topic_name``` - post index filtered by topic