Users
* GET /api/users - Index of all users
* POST /api/users - Signup

Session
* POST /api/session - Sign in
* DELETE /api/session - Sign out

Product
* GET /api/products - Get all products
* GET /api/products/:productId - Get specific products

Review
* GET /api/products/:productId/reviews - Get all reviews for specific product
* GET /api/products/:productId/reviews/:reviewId - Get specific review for specific product
* POST /api/products/:productId/reviews - Create a review for specific product
* DELETE /api/products/:productId/reviews/:reviewId - Delete a review for specific product
* PATCH /api/products/:productId/reviews/:reviewId - edit specific review for specific product

Cart 
* GET /api/carts - Get user's checkout cart
* PATCH /api/carts/cartId - Edit your own cart


