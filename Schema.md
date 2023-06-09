# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `index` on `username, unique: true`
+ `index` on `email, unique: true`
+ `index` on `session_token, unique: true`
+ `has_many` - `carts`
+ `has_many` - `reviews`
+ `has_many` - `favorites`
  
## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | float     | not null                       |
| `category`           | string    | not null                       |
| `style_code`         | int       | not null indexed, unique       | ? should this be letters or number or both
| `rating`             | integer   | not null                       |
| `size_fit`           | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


+ `has_many` - `reviews`
+ `has_many` - `carts`

  
## `cart` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key | 
| `product_id`      | bigint    | not null, indexed, foreign key |
| `quantity`        | int       | not null                       |
| `options`         | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to` - `user`  
+ `belongs_to` - `product`  
+ `product_id` references `product`
+ `user_id` references `users`

## `reviews` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `rating`          | integer   | not null                       |
| `product_id`      | bigint    | not null, indexed, foreign key |                
| `author_id`       | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to` - `author` // user  
+ `belongs_to` - `product`  
+ `author_id` references `users`
+ `product_id` references `product`
+ `index` on `author_id`
+ `index` on `product_id`

## `favorites` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |  
| `product_id`      | bigint    | not null, indexed, foreign key |                
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `product_id` references `product`
+ `belongs_to` - `product`  
+ `belongs_to` - `user`  
