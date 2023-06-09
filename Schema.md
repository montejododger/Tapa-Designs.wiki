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
| `style_code`         | string    | not null indexed, unique       |
| `rating`             | integer   | not null                       |
| `size_fit`           | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `index` on `style_code, unique: true`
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

+ `index` on `user_id, unique: true`
+ `index` on `product_id, unique: true`
+ `belongs_to` - `user`  
+ `belongs_to` - `product`  
+ `user_id` references `users`
+ `product_id` references `product`


## `reviews` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `rating`          | int       | not null                       |
| `product_id`      | bigint    | not null, indexed, foreign key |                
| `user_id`         | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `index` on `user_id`
+ `index` on `product_id`
+ `belongs_to` - `user`
+ `belongs_to` - `product`  
+ `user_id` references `users`
+ `product_id` references `product`

## `favorites` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |  
| `product_id`      | bigint    | not null, indexed, foreign key |                
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `index` on `user_id`
+ `index` on `product_id`
+ `belongs_to` - `product`  
+ `belongs_to` - `user`  
+ `user_id` references `users`
+ `product_id` references `product`
