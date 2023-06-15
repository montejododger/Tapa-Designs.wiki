## root
+ `GET /` - StaticPagesController # root

## users
+ `POST /api/users/` - create new user
+ `GET /api/users/:id` - get current user account information
+ `PATCH /api/users/:id` - update user account
+ `DELETE /api/users/:id` - delete account

## session
+ `GET /api/session/` - restore session
+ `POST /api/session/` - login
+ `DELETE /api/session/` - logout

## products 
+ `GET /api/products/` - access all products
+ `GET /api/products/searchresult` - returns search results
+ `GET /api/products/:id` - get a specific products information

## cart_items
+ `GET /api/cart_items/` - view a cart
+ `POST /api/cart_items/` - add item to cart
+ `PATCH /api/cart_items/:id` - update a specific item in the cart
+ `DELETE /api/cart_items/:id` - delete a specific item from the cart

## reviews
+ `POST /api/reviews/` - post a new review
+ `PATCH /api/reviews/:id` - update a specific review
+ `DELETE /api/reviews/:id` - delete a specific review
