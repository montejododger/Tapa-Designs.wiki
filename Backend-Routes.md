## root
+ GET / - StaticPagesController # root
## users
+ POST /api/users - create new user
+ GET /api/users/:id - get current user account information
+ PATCH /api/users/:id - update user account
+ DELETE /api/users/:id - delete account
## session
+ POST /api/session - login
+ DELETE /api/session - logout
## products // I need guidance with this since I don't have a category table but a category column
+ GET /api/products/:id - view specific product category
+ GET /api/category/:id - returns specific category // delete?
## reviews
+ POST /api/reviews - post a new review
+ PATCH /api/reviews/:id - update a review
+ DELETE /api/reviews/:id - delete a review
## cart
+ POST /api/cart - add item to cart
+ GET /api/cart/:id - get users cart
+ PATCH /api/cart/:id - update items in cart
+ DELETE /api/cart/:id - delete items in cart