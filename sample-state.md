{
  entities: {
    users: {
      1: {
        id: 1,
        username: "abirds123",
        email: "abirds123@gmail.com",
        first_name: "Al",
         last_name: "Bird"    
      },
    
      12: {
        id: 12,
        username: "blue_bird",
        email: "bluebird@gmail.com",
        first_name: "Blue",
         last_name: "Bird" 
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
        material_name: "wool",
        material_grade: 0,
        texture: "Fine",
        sustainability_impact_score: 82   
      },
    
      7: {
        id: 7,
        material_name: "tree fiber",
        material_grade: 00,
        texture: " Very Fine",
        sustainability_impact_score: 160   
      }
    },
    
    carts: {
      8: {
        id: 8,
        user_id: 35,
        status: "pending",
      },
    
      9: {
        id: 9,
        user_id: 24,
        status: "purchased 
      }
    },
    cart_items: {
      10: {
        id: 10,
        cart_id: 2,
        item_id: 5,
        quantity: 1  
      },
    
      11: {
        id: 11,
        cart_id: 15,
        item_id: 9,
        quantity: 4
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}