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
      5: {
        id: 5,
        user_id: 1,
        restaurant_id: 1,
        time: "6:00PM",
        num_guests: 3
      }
    },
    reviews: {
      3: {
        id: 3,
        author_id: 1,
        restaurant_id: 1,
        body: "Great dining experience!",
        food: 5,
        ambiance: 5,
        service: 5,
        value: 4
      }
    },
    favorites: {
      1: {
        id: 1,
        user_id: 1,
        restaurant_id: 4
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
      reservations: [5],
      reviews: [3],
      favorites: [1]
    }
  }
}
```