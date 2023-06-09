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
+ `has_many` - `reviews`
+ `has_many` - `favorites`
  
## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | float     | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `category`           | string    | not null                       |
| `style_code`         | string    | not null                       |
| `rating`             | integer   | not null                       |
| `size_fit`           | string    | not null                       |

+ `has_many` - `reviews`

  
## `cart_items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key | 
| `product_id`      | int       | not null, indexed, foreign key |
| `quantity`        | int       | not null                       |
| `options`         | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to` a `user`  
+ `belongs_to` a `product`  
+ `product_id` references a `product`
+ `user_id` references a `users`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `product_id`      | integer   | not null, indexed, foreign key |                
| `rating`          | integer   | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to` a `author` // user  
+ `belongs_to` a `product`  
+ `author_id` references `users`
+ `product_id` references `product`
+ `index` on `author_id`
+ `index` on `product_id`

## `favorites`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |  
| `product_id`      | integer   | not null, indexed, foreign key |                
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `product_id` references `product`
+ `belongs_to` a `product`  
+ `belongs_to` a `user`  
