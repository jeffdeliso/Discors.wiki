# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of server members
+ `GET /api/users/:id` - returns the user information of one user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in (also returns users servers and friends)
+ `DELETE /api/session` - log out

### `server memberships`
* `GET /api/server_memberships` - gets the current users servers (may not need)
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships/:id` - leave a server

### `servers`
+ `GET /api/servers` - returns a users servers (may not need)
+ `GET /api/servers/:id` - returns more detailed information on the currently selected server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - edits a server
+ `DELETE /api/servers/:id` - removes a server

### `channels`
+ `GET /api/channels` - returns a servers channels
+ `GET /api/channels/:id` - returns a channels messages
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - edits a channel
+ `DELETE /api/channels/:id` - removes a channel

### `messages`
* `GET /api/channels/:id/messages` - returns a channels messages (may not need)
* `POST /api/channels/:id/messages` - creates a new message in the channel by the current user (may not need)

### `friendships`
* `GET /api/friendships` - gets the current user's friends (may not need)
* `POST /api/friendships` - adds a friendship
* `DELETE /api/friendships/:id` - deletes a friendship

### `dm_channel_memberships`
* `GET /api/dm_channel_membership` - gets the current user's direct messaging rooms (may not need)
* `POST /api/dm_channel_membership` - creates a new dm_room_membership
* `DELETE /api/dm_channel_membership/:id` - deletes a dm_room_membership