```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jonathan",
        lastName: "Odom",
        username: "john123",
        email: "johnlovesdogs@gmail.com"
      },
      2: {
        firstName: "Olivia",
        lastName: "Yoon",
        username: "olivia123",
        email: "olivialikessomedogs@gmail.com"
      }
    },
    pets: {
      7: {
        id: 7,
        name: "Epi",
        breed: "Jack Russell Terrier",
        age: 15,  
        sex: F, 
        size: S,
        about: "Epi is spayed, good with kids and excellent at sleeping.",
        adopted_by: 1
      },
      11: {
        id: 11,
        name: "Nova",
        breed: "Husky",    
        location: "Oakland, CA",
        age: 8,  
        sex: F, 
        size: L,
        about: "Nova is spayed, house-broken, prefers a home with other dogs and eats dinner at 6pm sharp."
      }
    },
    favoritedPets: {
      1: {
        userId: 1,
        petId: 11,
      },
      2: {
        userId: 1,
        petId: 11,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"]
  },
  session: { currentUserId: 2 }
}
```