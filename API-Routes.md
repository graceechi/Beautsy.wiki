### User (Account Page, Order History Page, Favorites Pages)
* GET `/api/users/:userId`
* PUT `/api/users/:userId` (update shipping info before shipped)

### Product Listings
* GET `/api/products`

### Single Product Info/Reviews
* GET `/api/products/:productId`

### Orders
* POST `/api/orders`
* DELETE `/api/orders/:orderId` (cancel an item or delete entire order before it is shipped)

### Reviews
* POST `/api/reviews`
* PUT `/api/reviews/:reviewId`

### Favorites (Bonus)
* POST `/api/users/:userId/favorites/:productId`
* DELETE `/api/users/:userId/favorites/:productId`