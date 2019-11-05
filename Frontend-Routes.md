# Frontend Routes

Our components are organized as follows:
* Root 
  - App
    + NavBar
    + (main component goes here)
    + Footer
The following routes, defined in App, will render components between NavBar and Footer.
* / 
  - Home
* /account (log in)
  - SessionForm(s)
* /account (sign up)
  - SessionForm
* /collections/mens or /collections/womens or collections/kids
  - ItemsIndex
* /products/shoes
  - ShoeItem
* /products/accessories
  - AccessoryItem
* /cart/new
  - CartForm
* /cart/:cartId
  - CartShow
* /cart/:cartId/edit
  - CartForm
* /pages
  - Additional information unrelated to user


  
