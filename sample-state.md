```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "abirds123",
        email: "abirds123@gmail.com",
        firstName: "Al",
         lastName: "Bird"    
      },
    
      12: {
        id: 12,
        username: "blue_bird",
        email: "bluebird@gmail.com",
        firstName: "Blue",
         lastName: "Bird" 
      }
    },
    shoes: {
      2: {
        gender: "woman",
        style: "Runners",
        hue: "Natural Grey",
        size: 6,
        price: 95
      },
      3: {
        gender: "man",
        style: "Skippers",
        hue: "Chalk",
        size: 12,
        price: 95
      },
      4: {
        gender: "woman",
        style: "Loungers",
        hue: "Kauri Marine Blue",
        size: 7,
        price: 95
      }
    },
    accessories: {
      12: {
        id: 12,
        accessory: "insole",
        gender: "woman",
        hue: "Natural Grey",
        size: 6,
        price: 15
    },
    materials: {
      6: {
        id: 6,
        materialName: "wool",
        materialGrade: 0,
        texture: "Fine",
        sustainabilityImpactScore: 82   
      },
    
      7: {
        id: 7,
        materialName: "tree fiber",
        materialGrade: 00,
        texture: " Very Fine",
        sustainabilityImpactScore: 160   
      }
    },
    
    carts: {
      8: {
        id: 8,
        userId: 35,
        status: "pending",
      },
    
      9: {
        id: 9,
        userId: 24,
        status: "purchased 
      }
    },
    cartItems: {
      10: {
        id: 10,
        cartId: 2,
        itemId: 5,
        quantity: 1  
      },
    
      11: {
        id: 11,
        cartId: 15,
        itemId: 9,
        quantity: 4
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { id: 25 }
}
```