# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `firstName`       | string    | not null                  |
| `lastName`        | string    | not null                 | 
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
+ `has_many` - `cart_items`

## `carts` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |      
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `index` on `user_id`
+ `belongs_to` - `user`
+ `has_many` - `cart_items`
+ `user_id` references `users_id` `foreign_key`


  
## `cart_items` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `cart_id`         | bigint    | not null, indexed, foreign key | 
| `product_id`      | bigint    | not null, indexed, foreign key |
| `quantity`        | int       | not null                       |
| `options`         | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `index` on `cart_id`
+ `index` on `product_id`
+ `belongs_to` - `carts`  
+ `belongs_to` - `products`  
+ `user_id` references `carts_id` `foreign_key`
+ `product_id` references `products_id` `foreign_key`


## `reviews` `JOIN`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |  
| `product_id`      | bigint    | not null, indexed, foreign key |
| `title`           | text      | not null                       |     
| `body`            | text      | not null                       |
| `rating`          | int       | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `index` on `user_id`
+ `index` on `product_id`
+ `belongs_to` - `user`
+ `belongs_to` - `product`  
+ `user_id` references `users_id` `foreign_key`
+ `product_id` references `products_id` `foreign_key`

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
+ `user_id` references `users_id` `foreign_key`
+ `product_id` references `product_id` `foreign_key`
