# Sample State

```js
{
  entities: {
    servers: {
      1: {
        id: 1,
        name: "westeros",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        adminId: 1,
        rootChannel: 1
      },
      2: {
        id: 2,
        name: "stark",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        adminId: 2,
        rootChannel: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        serverId: 1
      },
      2: {
        id: 2,
        name: "general",
        serverId: 2
      },
      3: {
        id: 3,
        name: "1-2",
        serverId: null
      }
    },
    voiceChannels: {
      1: {
        id: 1,
        name: "General",
        serverId: 1
      },
      2: {
        id: 2,
        name: "General",
        serverId: 2
      }
    },
    friends: [3, 4],
    friendRequests: {
      8: {
        id: 8,
        friend_id: 55,
        user_id: 2
      }
    },
    users: {
      3: {
        id: 3,
        username: "user3",
        email: "user3@gmail.com",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        servers: [1, 2],
        online: false
      },
      2: {
        id: 2,
        username: "user2",
        email: "user2@gmail.com",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        serverIds: [1, 3],
        online: true
      }
    }
  },
  notifications: {
    dm: {
      28: {
        channelId: 28
        authorId: 59
        count: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    server: ["Server name cannot be blank"],
    channel: ["Channel name cannot be blank"],
  },
  session: { 
    id: 2 
  }
}
```