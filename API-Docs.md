- GET /api/products Get all Products
- GET /api/products/1 Get Product with id=1
- POST /api/products Add new Product
- PUT /api/products/1 Edit existing Product with id=1
- DELETE /api/products/1 Delete existing Product with id=1

***
- GET /api/cart Get current cart
- POST /api/cart/senderid Will be called if a senderbutton is pushed. Adds a new entry to the cart or counts the counter about 1

***
- GET /api/orders Get all orders
- GET /api/orders/1 Get order with id=1
- POST /api/orders Create new order
- PUT /api/orders/1 update order with id=1
- DELETE /api/orders/1 delete order with id=1

***
- POST /api/sender adds a dashbutton to the database (macaddress and comment needed)
- GET /api/sender get all dashbuttons from the database

***
- GET /api/config/1 Get config for sender 1
- POST /api/config add new config