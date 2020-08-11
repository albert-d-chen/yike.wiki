## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on username, unique:true
* index on email, unique:true
* index on session_token, unique:true

## `products`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `product_name`  | string        | not null              |
| `description`   | string        | not null              |
| `price`         | float         | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `shopping_carts`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `product_id`    | integer       | not null, indexed, foreign key |
| `checked_out`   | boolean       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* user_id associates users
* index on user_id
* product_id associates products
* index on product_id

## `cart_items`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `product_id`    | integer       | not null, foreign key |
| `cart_id`       | integer       | not null, foreign key |
| `quantity`      | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
