**Our components are organized as follows:**

* `Root`
  * `App`
    * `NavBar`
      * Sign In
      * Categories
      * Search Bar 
      * Cart
    * `MainComponent`
    * `Footer`

**The following routes, defined in** `App`**, will render components between** `NavBar` **and** `Footer`**:**

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
* `/products`
  * `ProductsIndex`
* `/products/:productId`
  * `ProductShow`
    * `productName`
    * `description`
    * `type`
    * `price`
    * `size` 
    * `color` 
* `/reviews`
    * `ReviewIndex`
* `/reviews/:reviewId`
    * `ReviewShow`
* `/reviews/new`
    * `ReviewForm`
* `/reviews/:reviewId/edit`
    * `ReviewForm`
* `/cart/:cartId`
    * `CartShow`
* `/cartItems/:cartItemId`
    * `CartItemShow`
* `/cartItems/:cartItemId/edit`
    * `CartItemForm`
    

