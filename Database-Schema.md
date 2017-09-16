## MVP Schema

### Posts

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| name | string | not null |
| tagline | string | not null |
| redirect_url | string | not null |
| screenshot_url | string | not null |
| category_id | integer | not null |
| user_id | integer | not null |

* belongs to: user [, category]
* has many:   comments

* maintains urls to fetch product data from product maker?
* where does post product data come from?

### Users

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key |
| username     | string       | not null, unique |
| headline | string | |
| email        | string       | not null, unique |
| twitter_username  | string | unique |
| facebook_username | string | unique |
| anglelist_username | string | unique |
| website_url | string | |
| image_url | string | |

* has many: posts, comments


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

### Collections

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Likes

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Tags

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Follows

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Notifications

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |