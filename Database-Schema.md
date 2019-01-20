# Database Schema

## `users`
| column name       | data type | details                     |
|:------------------|:---------:|:----------------------------|
| `id`              | integer   | not null, primary key       |
| `username`        | string    | not null, indexed, unique   |
| `email`           | string    | not null, indexed, unique   |         
| `password_digest` | string    | not null                    |
| `session_token`   | string    | not null, indexed, unique   |
| `online_status`   | string    | not null, default: 'online' |
| `image_url`       | string    | not null, default           |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
   
## `servers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed, unique      |
| `admin_id`           | integer   | not null, indexed, foreign key |
| `image_url` (maybe)  | string    | not null, default              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `admin_id` references `users`
  
## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `server_id`       | integer   | indexed, foreign key           |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:name, server_id], unique: true`

## `server_memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `server_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:user_id, :server_id], unique: true`

## `friendships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `friend_id`       | integer   | not null, indexed, foreign key |
| `status` (maybe)  | string    | not null, default: 'pending'   |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:user_id, :friend_id], unique: true`

## `messages`
| column name       | data type | details                        |
|:------------------------|:---------:|:-------------------------------|
| `id`                    | integer   | not null, primary key          |
| `body`                  | string    | not null                       |
| `author_id`.            | integer   | not null, indexed, foreign key |
| `channel_id`            | integer   | not null, indexed, foreign key |            
| `created_at`            | datetime  | not null                       |
| `updated_at`            | datetime  | not null                       |

+ `author_id` references `users`

## `dm_channel_memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `channel_id`      | integer   | not null, indexed, foreign key |
| `user_id`         | string    | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:channel, user_id], unique: true`
