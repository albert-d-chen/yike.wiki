## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 

### **`users`**
* `GET /api/users` - Return user
* `POST /api/users` - Create a new user

### **`session`**
* `POST /api/session` - Login user
* `DELETE /api/session` - Logout user

### **`reviews`**
* `GET /api/reviews` - Return all reviews
* `GET /api/reviews/:id` - Return specific review
* `POST /api/reviews` - Create a review 
* `PATCH/PUT /api/reviews/:id` - Edit a review
* `DELETE /api/session` - Delete a review

### **`cart`**
* `GET /api/users/cart` - Return user's shopping cart
* `POST /api/users/cart/product_id` -  Add item to user's shopping cart 
* `DELETE /api/users/cart/product_id` - Remove item from user's shopping cart