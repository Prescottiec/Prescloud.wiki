``` javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "prescottie",
        email: "carlsonprescott@gmail.com",
      },
      2: {
        id: 2,
        username: "vince_ngai",
        email: "vincengai@gmail.com",
      },
      3: {
        id: 3,
        username: "sam_walker",
        email: "walkersam@gmail.com",
      }
    },
    tracks: {
      21: {
        id: 11,
        title: "Just My Imagination",
        artistId: 50,
        albumTitle: "Sky's the limit",
      },
      25: {
        id: 10,
        title: "Wedding Dress",
        artistId: 51,
        albumTitle: "Solar",
      },
      29: {
        id: 12,
        title: "Fantasy",
        artistId: 51,
        albumTitle: "DayDream",
      }
    },
    comments: {
      1: {
          body: "FIREEEEE",
          userId: 40,
          trackId: 11
      },
      10: {
          body: "banger",
          userId: 50,
          trackId: 10
      },
      20: {
          body: "hella good",
          userId: 60,
          trackId: 12
      },
    }
  }, 
  ui: {
    loading: true/false
  },
  errors: {
    loginErrors: ["Incorrect username/password combination"],
    trackErrors: ["Track title cannot be blank"],
    commentErrors: ["Body cannot be blank"]
  },
  session: { currentUserId: 25 }
}

```