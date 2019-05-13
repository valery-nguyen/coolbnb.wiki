
```
{
  entities: {
    spots: {
      5cca1345aa86acf11cfb1ed6: {
        id: "5cca1345aa86acf11cfb1ed6",
        host_id: 3,
        name: "Friendly Hostel with Community #3",
        description: "We are a social hostel!",
        img_url: [],
        lng: -122.4151182,
        lat: 37.8072961,
        street_address: "2500 Mason St",
        city: "San Francisco",
        state: "CA",
        zip: 94108,
        price: 327.00,
        occupancy: 3,
        date: "2019-05-01T21:44:37.130Z"
       }
    },
    users: {
      5cc726fc047c6a3564: {
        user_id: "5cc726fc047c6a3564",
        username: “Valery”, 
      },
    },
    bookings: {
      5cd9a9fgd621bg4fg5d12df5: {
        id: "5cd9a9fgd621bg4fg5d12df5",
	user_id: "5cc726fc047c6a3564",
        spot_id: "5cca1345aa86acf11cfb1ed6",
        start_date: "2019-05-22T03:59:00.000Z",
        end_date: "2019-05-24T04:00:00.000Z",
        created_at: "2019-05-13T17:31:41.973Z"
      },
    }
  ui: {
    active_search {
      active: true,
      bounds: { 
        ne: { lat: 370.8174879798, lng: -122.3829559945068 },
        sw: { lat: 37.79985696777806, lng: -122.43668600549313 }
      }
      start_date: 5/23/19,
      end_date: 5/26/19,
      guest_count: { adults: 2, children: 0, infants: 0 },
      location: { lat: 37.79985696777802, lng: -122.43668600549523 },
      priceRange: {minValue: 0, maxValue: 1000}
    }
  },
  errors: {
    session: [],
    booking: ["Could not create booking!"],
  },
  session: {
    isAuthenticated: true,
    session_id: "5cvcfgsdfth56j4dfg7df",
    user: {
        token: {id: "5cvcfgsdfth56j4dfg7df", iat: 1557775652, exp: 1557779252},
        username: "Valery"
    }
  }
}
```