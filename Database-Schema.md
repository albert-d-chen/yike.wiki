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

* indexed on `username, unique:true`
* indexed on `email, unique:true`
* indexed on `session_token, unique:true`

## `products`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `category_id`   | integer       | not null, indexed, foreign_key |
| `product_name`  | string        | not null                       |
| `description`   | text          | not null                       |
| `type`          | string        | not null                       |
| `price`         | float         | not null                       |
| `size`          | integer       | not null                       |
| `color`         | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `category_id` associates with `category`
* indexed on `category_id`

## `shopping_cart`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `checked_out`   | boolean       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `user_id` associates `shopping_cart` with `user`
* indexed on `user_id`

## `cart_items`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `product_id`    | integer       | not null, indexed, foreign_key |
| `cart_id`       | integer       | not null, indexed, foreign_key |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `product_id` associates `shopping_carts` with `products` listing
* indexed on `product_id`
* `cart_id` associates `products` listing with `shopping_carts`
* indexed on `cart_id`

## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `product_id`    | integer       | not null, indexed, foreign_key |
| `rating`        | integer       | not null                       |
| `body`          | text          |                                |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `user_id` associates `reviews` with `users`
* indexed on `user_id`
* `product_id` associates `reviews` with `products` listing
* indexed on `product_id`
