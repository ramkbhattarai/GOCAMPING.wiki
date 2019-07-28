







{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'basu',
        lastName: 'bhattarai',
        email: 'basu@gmail.com'
      },
      2: {
        id: 2,
        firstName: 'nani',
        lastName: 'bhattarai',
        email: "nani@gmail.com"
      }
    },

    sites: {
      1: {
        id: 1,
        title: 'mountain view',
        body:'It wonderful to take a look of mountains.',
        host_id: 1,
        cost: 2,
        lat: 2.33,
        log: 3.22,
        check_in: 1990/2/3,
        check_out: 1990/3/5,
        guest_id: 3,
        campfire: true,
        wifi: true,
        toilet: true,
        shower_room: true
      },

    reviews: {
      1: {
        id: 1,
        body: "we enjoyed!",
        author_id: 1,
        site_id: 1
      }
    },

      bookings: {
        1: {
          id: 1,
          site_id: 1,
          guest_id: 1,
          guest_number: 3,
          check_in: 1990/1/2,
          check_out: 1990/1/5,
          status: "booked"
        }
      }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"]
  },
  session: { current_user_id: 1 }
  }
}