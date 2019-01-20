## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + (main component goes here)


The following routes, defined in `App`, will render components.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/register`
  + `SessionForm`
+ `/channels/@me`
  + `ServersIndex`
  + `FriendsIndex`
  + `DirectMessagesIndex`
+ `channels/@me/:channelId`
  + `ServersIndex`
  + `DirectMessagesIndex`
    + `DMChannelMessages`
+ `channels/:serverId/:channelId`
  + `ServersIndex`
  + `ServerMembersIndex`
  + `ChannelsIndex`
    + `ChannelMessages`
