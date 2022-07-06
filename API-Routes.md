### Product Listings
* GET `/api/products`

### Single Product Info/Reviews
* GET `/api/products/:productId`

### User (Account Page, Order History Page, Favorites Pages)
* GET `/api/users/:userId`
* PUT `/api/users/:userId` (update shipping info before shipped)

### Orders
* POST `/api/orders`
* DELETE `/api/orders/:orderId` (cancel an item or delete entire order before it is shipped)

### Reviews
* POST `/api/reviews`
* PUT `/api/reviews/:reviewId`

### Favorites
* POST `/api/users/:userId/favorites/:productId`
* DELETE `/api/users/:userId/favorites/:productId`