# Sample State
```javascript
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Chez Panisse",
        city: "Berkeley",
        rating: 5,
        images: [a.jpg, b.jpg, c.jpg]
      }
    },
    reservations: {
    },
    reviews: {
    },
    favorites: {
      1: {
      }
    }
  }

  ui: {
    loading: false
  }

  errors: ['Invalid Credentials']

  session: {
    currentUser: {
      id: 1,
      email: bob@mail.com,
      favorites: [1, 4, 12]
    }
  }
}
```