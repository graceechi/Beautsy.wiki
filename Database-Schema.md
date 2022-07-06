![full_beautsy_db](https://user-images.githubusercontent.com/90019010/177608411-4788773d-eaf6-48b5-be3e-2894b3cc1f9f.png)

![minimal_beautsy_db](https://user-images.githubusercontent.com/90019010/177608649-2d441891-e8f9-4f49-b271-ef6833a355c1.png)

### `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| full_name | string(40) | not null |
| username | string(20) | not null, unique |
| email | string(40) | not null, unique |
| hashedPassword | string | not null, BINARY |
| address | string(100) | not null |

### `products`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string(255) | not null |
| imageUrl | string(255) | not null |
| description | text | not null |
| price | float| not null |
| category_id | integer | not null, fk |

* `category_id` references `categories` table

### `categories`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string(40) | not null |

### `orders`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| order_number | integer | not null |
| total | float | not null |
| full_name | string(40) | not null |
| address | string(100) | not null |
| user_id | integer | not null, fk |
| created_at | datetime | not null |

* `user_id` references `users` table

### `order_items`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| quantity | integer | not null |
| order_id | integer | not null, fk |
| product_id | integer | not null, fk |

* `order_id` references `orders` table
* `product_id` references `products` table

### `reviews`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| review | text | not null |
| user_id | integer | not null, fk |
| product_id | integer | not null, fk |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users` table
* `product_id` references `products` table

### `favorites`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, fk |
| product_id | integer | not null, fk |

* `user_id` references `users` table
* `product_id` references `products` table