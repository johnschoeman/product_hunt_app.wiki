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

* belongs to: user, category
* has many:   comments

* maintains urls to fetch product data from product maker?
* where does post product data come from?

### Users

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key |
| username     | string       | not null, unique |
| email        | string       | not null, unique |


### Comments

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Collections

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |


## Bonus Schema

### Likes

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Tags

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |

### Notifications