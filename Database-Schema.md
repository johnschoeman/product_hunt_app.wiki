## MVP Schema

### Products

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| name         | string       | not null |
| tagline      | string       | not null |
| redirect_url | string       | not null |
| screenshot_url | string     | not null |
| category_id  | integer      | not null |
| user_id      | integer      | not null |

* belongs to: user [, topic] [,collection]
* has many: comments
* has_many: upvotes

* maintains urls to fetch product data from product maker?
* where does post product data come from?

### Users

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key |
| username     | string       | not null, unique |
| password_digest| string | not null |
| session_token | string |not null |
| headline | string | |
| email        | string       | not null, unique |
| twitter_username  | string | unique |
| facebook_username | string | unique |
| anglelist_username | string | unique |
| website_url | string | |
| image_url | string | |

* has many: products, comments, collections


### Comments

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| body | text | not null |
| url | string | not null |
| parent_comment_id | integer | |
| user_id | integer | not null |
| post_id | integer | not null |

* belongs to: user, post

## Bonus Schema

### Collection

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| user_id | integer | not null |
| collection_name | integer | not null |

* has_many products
* belongs to user

### Collections ( Join Table )

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| product_id   | integer    | not null |
| collection_id | integer | not null |

### Upvote - polymorphic (products, comments)

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| user_id | integer | not null |
| upvotable_id | integer | not null |
| upvotable_type | string | not null, inclusion |

* [user_id, upvotable_id, upvotable_type] uniqueness
* belongs to user
* belongs to upvotable

### Tag (topic)
| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| title | string | not null |
| post_id | integer | not null |

[title, post_id] uniqueness
has many products

### Tags (join table)
| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| post_id | string | not null |
| tag_id | integer | not null |

### Follow (polymorphic joins table?  users can follow other users/topics/collections)

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| followable_id | integer | not null |
| followable_type | string | not null |
| follower_id | integer | not null |