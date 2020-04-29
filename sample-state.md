```javascript
{
  entities: {
    boards: {
      1: {
        id: 1,
        title: "florals",
        description: "sweet flower",
        secret: false,
        userId: 7,
        followerIds: Jen said using selector but not sure how to do
      },
      2: {
        id: 2,
        title: "donuts Rilakkuma",
        description: "is it 2 sweet",
        secret: false,
        userId: 11,
        followerIds: Jen said using selector but not sure how to do
      },
    },
    follows: {
      1: {
        id: 1,
        followerId: 20,
      },
      2: {
        id: 2,
        followerId: 8,
      },
    },
    pins: {
      1: {
        id: 1,
        title: "The Poppy",
        description: "rainbow poppy",
        imageUrl: "????????????????????????",
        userId: 13
      },
      2: {
        id: 2,
        title: "Your Donut",
        description: "a Bear named Rilakkuma",
        imageUrl: "?????????????????????????????",
        userId: 6
      },
    },
    users: {
      1: {
        id: 1,
        username: "funnybunny",
        email: "funbb@cool.com",
        imageUrl: "",
        boards: [1],
        follows: {
          followers: Jen said using selector but not sure how to do
          followings: Jen said using selector but not sure how to do
        }
      },
      13: {
        id: 13,
        username: "breadMuffin",
        email: "bmuffin@bb.com",
        imageUrl: "",
        boards: [2],
        follows: {
          followers:Jen said using selector but not sure how to do
          followings: Jen said using selector but not sure how to do
        }
      }
    }
  },
  ui: {
    loading: false,
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 13
  }
}
```