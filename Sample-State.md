```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jonathan",
        lastName: "Odom",
        username: "john123",
        email: "johnlovesdogs@gmail.com",
        zip_code: "98008"
      },
      2: {
        firstName: "Olivia",
        lastName: "Yoon",
        username: "olivia123",
        email: "olivialikessomedogs@gmail.com",
        zip_code: "94016"
      }
    },
    pets: {
      7: {
        id: 7,
        name: "Epi",
        breed: "Jack Russell Terrier",    
        location: "Walnut Creek, CA",
        age: 15,  
        sex: F, 
        size: S,
        about: "Epi is spayed, good with kids and excellent at sleeping."
        source: 3
      },
      11: {
        id: 7,
        name: "Nova",
        breed: "Husky",    
        location: "Oakland, CA",
        age: 8,  
        sex: F, 
        size: L,
        about: "Nova is spayed, house-broken, prefers a home with other dogs and eats dinner at 6pm sharp.",
        source: 3
      }
    },
    favoritedPets: {
      1: {
        userId: 1,
        chirpId: 7,
      },
      2: {
        likerId: 1,
        chirpId: 7,
      }
    },
    sources: {
      3: {
        name: Westport Humane Society,
        address: 455 Post Rd E, Westport, CT,
        email: info@cthumane.org,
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