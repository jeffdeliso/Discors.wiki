# Sample State

```js
{
  entities: {
    servers: {
      1: {
        id: 1,
        name: "Dogs",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        adminId: 1,
        channelIds: [1, 2],
        memberIds: [1, 2],
      },
      2: {
        id: 2,
        name: "Cats",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        adminId: 2,
        channelIds: [3, 4],
        memberIds: [1, 2],
      },
      3: {
        id: 3,
        name: "Cat-Dogs",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        adminId: 2,
        channelIds: [5, 6]
        memberIds: [1, 2],
      },
    },
    channels: {
      1: {
        id: 1,
        name: "Dog chat",
        serverId: 1
      },
      2: {
        id: 2,
        name: "Don not do this",
        serverId: 1
      }
      3: {
        id: 3,
        name: "DM Channel",
        serverId: null
      }
    messages: {
      1: {
        id: 1,
        body: "body1",
        authorId: 1,
        channelId: 1,
        createdAt: 2018-08-07 22:17:21.264413,
      },
      2: {
        id: 2,
        body: "body2",
        authorId: 2,
        channelId: 1,
        createdAt: 2018-08-07 22:17:21.264413,
      }
    users: {
      3: {
        id: 3,
        username: "user3",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
      },
      2: {
        id: 2,
        username: "user2",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    serverForm: ["Server name cannot be blank"],
  },
  session: { currentUser: {
        id: 1,
        username: "user1",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        serverIds: [1, 3],
        dmChannelIds: [4, 6]
      } 
   }
}
```