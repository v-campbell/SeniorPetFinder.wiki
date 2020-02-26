```
{
entities: {
users: {
  1: {
    id: 1,
    username: 'jon123',
    firstName: 'Jonathan',
    lastName: 'Odom',
    email: 'jonlovesdogs@gmail.com',
  }
  2: {
    id: 2,
    userName: 'olivia123',
    firstName: 'Olivia',
    lastName: 'Yoon',
    emailAddress: 'olivialikessomedogs@gmail.com',
  }
}
pets: {
  7: {
    id: 1,
    name: 'Nova',
    breed: 'Husky'
    location: 'Eugene, Oregon',
    age: 9,
    sex: 'F',
    size: 'L',
    about: 'Spayed, housebroken, loves baths',
    source_id: 1
  }
}
favoritedPets: {
  1: {
    user_id: 1,
    pet_id: 7
  }
  3: {
    user_id: 1,
    pet_id: 7
  }
},
ui: {
   loading: true/false
},
errors: {
login: ["Incorrect username/password combination"],
reviewForm: ["Review title cannot be blank"],
},
session: { currentUserId: 1 }
}

```

