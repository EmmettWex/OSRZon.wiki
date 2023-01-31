``` JavaScript
{
  entities: {
    items: {
      1: {
        id: 1,
        name: "Rune Scimitar",
        price: 40000, // gold pieces
        description: "description here",
        cart_id: 1 (nullable)
      },
      2: {
        id: 1,
        name: "Abyssal Whip",
        price: 750000, // gold pieces
        description: "description here",
        cart_id: 2 (nullable)
      },
      3: {
        id: 1,
        name: "Nature Rune",
        price: 250, // gold pieces
        description: "description here",
        cart_id: 1 (nullable)
      }
    },
    users: {
      11: {
        id: 11,
        username: "user1"
      },
      25: {
        id: 25,
        username: "user2"
      }
    },
    reviews: {
        1: {
           id: 1, 
           rating: 1,
           description: "This item is totally garbage, it was dinged up when I got it.",
           author_id: 1,
           item_id: 1
        }
    },
    cart: {
        1: {
           id: 1, 
           user_id: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Must select a rating"],
  },
  session: { currentUserId: 25 }
}
```