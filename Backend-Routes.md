## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 

### **`users`**
* `GET /api/users/:id` - Return specific user profile
* `POST /api/users` - Create a new user

### **`session`**
* `POST /api/session` - Login user
* `DELETE /api/session` - Logout user

### **`products`**
* `GET /api/products` - Return all products
* `GET /api/products/:id` - Return specific product information

//not sure if below needed
* `POST /api/products` - Create a new product
* `PATCH/PUT /api/products/:id - Edit a product
* `DELETE /api/products/:id - Remove a product

### **`reviews`**
* `GET /api/reviews` - Return all reviews
* `GET /api/reviews/:id` - Return specific review
* `POST /api/reviews` - Create a review 
* `PATCH/PUT /api/reviews/:id` - Edit a review
* `DELETE /api/session` - Delete a review

### **`carts`**
* `GET /api/users/cart` - Return user's shopping cart
* `POST /api/users/cart/product_id` -  Add item to user's shopping cart 
* `PATCH/PUT /api/users/cart/product_id` - Edit an item in the user's shopping cart
* `DELETE /api/users/cart/product_id` - Remove item from user's shopping cart