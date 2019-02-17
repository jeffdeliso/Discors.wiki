# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `PATCH /api/users` - updates current user
+ `GET /api/users/data` - returns all the current users data(servers, friends, channels, friend requests)

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `server memberships`
* `GET /api/server_memberships` - gets the current users servers (may not need)
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships/:id` - leave a server

### `servers`
+ `GET /api/servers` - returns all the servers
+ `POST /api/servers` - creates a server
+ `DELETE /api/servers/:id` - removes a server or unsubscribes a user from a server
+ `POST /api/servers/join` - joins a server
+ `GET /api/servers/:id/members` - returns a servers members

### `channels`
+ `GET /api/channels` - returns a servers channels
+ `POST /api/channels` - creates a channel
+ `DELETE /api/channels/:id` - removes a channel

### `audio_channels`
+ `GET /api/audio_channels` - returns a servers audio channels
+ `POST /api/audio_channels` - creates a audio channel
+ `DELETE /api/audio_channels/:id` - removes a audio channel

### `friend_requests`
* `DELETE /api/friend_requests/:id` - deletes a friend requests
* `POST /api/friend_requests` - creates a friend request
* `PATCH /api/friend_requests/:id` - accepts a friend requests

### `friends`
* `DELETE /api/friends/:id` - deletes a friendship

### `dm_channel_memberships`
* `POST /api/dm_channel_membership` - creates a new dm_room_membership
* `DELETE /api/dm_channel_membership/:id` - deletes a dm_room_membership