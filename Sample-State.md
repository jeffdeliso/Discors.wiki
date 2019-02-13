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
    }
    voiceChannels: {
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
    },
    friends: [1, 2, 3],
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
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        serverIds: [1, 3],
        dmChannelIds: [4, 6]
      },
      2: {
        id: 2,
        username: "user2",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        serverIds: [1, 3],
        dmChannelIds: [4, 6]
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
    currentUserId: 2 
  }
}
```