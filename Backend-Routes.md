# **Backend Routes**
## **HTML**
* GET / StaticPagesController#root
## **API Endpoints**
### **users**
* GET /api/users/:id - returns the user's information and cart_items
* POST /api/users - sign up
### session
* POST /api/session - log in 
* DELETE /api/session - log out
### shoes
* GET /api/shoes - returns shoes (filtered by data/params)
* GET /api/shoes/:id - returns a specific pair of shoes
* POST /api/shoes - creates shoes
* PATCH /api/shoes/:id - edits shoes (with hue, style, material, size)
* DELETE /api/shoes/:id - removes shoes
### accessories
* GET /api/accessories - returns accessories (filtered by data/params)
* GET /api/accessories/:id - returns an accessory
* POST /api/accessories - creates accessories
* PATCH /api/accessories/:id - edits accessory (with hue, style, material, size)
* DELETE /api/accessories/:id - removes accessory
### materials
* GET /api/materials - returns materials (filtered by data/params)
* GET /api/materials/:id - returns a material type
### items
* GET /api/items/:returns items by gender (filtered by shoeId)
### cart_items
* POST /api/cart_items/:user_id/items - adds an item to cart
* DELETE /api/cart_items/:user_id/items - removes an item from cart