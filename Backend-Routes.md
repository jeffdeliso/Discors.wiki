# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of server members
+ `GET /api/users/:id` - returns the user information of one user
+ `POST /api/users` - sign up
+ `PATCH /api/users` - updates current user
+ `GET /api/users/data` - returns all the current users data

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `server memberships`
* `GET /api/server_memberships` - gets the current users servers (may not need)
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships/:id` - leave a server

### `servers`
+ `GET /api/servers` - returns a users servers (may not need)
+ `GET /api/servers/:id` - returns one server
+ `POST /api/servers` - creates a server
+ `DELETE /api/servers/:id` - removes a server or unsubscribes a user from a server
+ `POST /api/servers/join` - joins a server
+ `GET /api/servers/:id/members` - returns a servers members

### `channels`
+ `GET /api/channels` - returns a servers channels
+ `GET /api/channels/:id` - returns a channel
+ `POST /api/channels` - creates a channel
+ `DELETE /api/channels/:id` - removes a channel

### `audio_channels`
+ `GET /api/audio_channels` - returns a servers audio channels
+ `GET /api/audio_channels/:id` - returns a audio channel
+ `POST /api/audio_channels` - creates a audio channel
+ `DELETE /api/audio_channels/:id` - removes a audio channel

### `friend_requests`
* `GET /api/friend_requests` - gets the current user's friend requests
* `DELETE /api/friend_requests/:id` - deletes a friend requests
* `POST /api/friend_requests` - creates a friend request
* `PATCH /api/friend_requests/:id` - accepts a friend requests

### `friends`
* `GET /api/friends` - gets the current user's friends
* `DELETE /api/friends/:id` - deletes a friendship

### `dm_channel_memberships`
* `GET /api/dm_channel_membership` - gets the current user's direct messaging rooms
* `POST /api/dm_channel_membership` - creates a new dm_room_membership
* `DELETE /api/dm_channel_membership/:id` - deletes a dm_room_membership