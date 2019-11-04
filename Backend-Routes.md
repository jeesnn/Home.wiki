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

### items
### cart_items