![nope-schema](https://user-images.githubusercontent.com/105745865/195449011-ca25d1c3-3986-4a3f-8cc4-e48ef62ac468.png)


# **Database Schema**

## `businesses`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| owner_id       | integer   | not null,                 |
| business_name  | string    | not null, unique          |
| email          | string    | not null, unique          |
| phone          | string    | not null, unique          |
| street_address | string    | not null, unique          |
| city           | string    | not null                  |
| zipcode        | integer   | not null                  |
| state          | string    | not null                  |
| country        | string    | not null                  |
| about          | string    | not null                  |
| longitude      | integer   | not null                  |
| latitude       | integer   | not null                  |
| price_range    | integer   | not null                  |
| website        | string    |                           |

* `owner_id` references `users` table

## `business_images`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| business_id    | integer   | not null,                 |
| url            | string    | not null, unique          |


* `business_id` references `business` table

## `reviews`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null                  |
| business_id    | integer   | not null                  |
| review         | string    | not null                  |
| rating         | integer   | not null                  |
| created_at     | date      | not null                  |
| updated_at     | date      | not null                  |

* `user_id` references `users` table
* `business_id` references `business` table

## `tags`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| tag            | string    | not null                  |

## `business_tags`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| business_id    | string    | not null                  |
| tag_id         | string    | not null                  |

* `tag_id` references `tags` table
* `business_id` references `business` table

## `users`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| first_name     | string    | not null                  |
| last_name      | string    | not null                  |
| email          | string    | not null, unique          |
| username       | string    | not null, unique          |
| user_avatar    | string    | not null                  |
| hashedpassword | string    | not null                  |
