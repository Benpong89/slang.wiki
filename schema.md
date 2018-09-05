# Database Schema
## `users`
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `username`  | string |not null, indexed |
| `email` | string  |not null, indexed, unique |
| `img_url`  | string  |not null |
| `password_digest`  | string  |not null  |
| `session_token` | string  |not null, indexed, unique  |
| `created_at`  | datetime  |not null  |
| `updated_at`  | datetime  |not null |
* index on `username, unique: true`
* index on `session_token, unique:true`

## conversations
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `user_id` | integer  |not null, indexed, foreign key |
| `channel_id` | integer  |indexed, foreign key |
| `direct_message_id` | integer  |indexed, foreign key |
| `message_id` | integer  |not null, indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `user_id` references `users`
* `channel_id` references `channels`
* `direct_message_id` references `direct_messages`
* `message_id` references `messages`

## channels
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `channel_name`  | string |not null, indexed |
| `message_id`  | integer  |not null, indexed, foreign key |
| `conversation_id`  | integer  |not null, indexed, foreign key |
| `channel_group_id`  | integer  |not null, indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `message_id` references `messages`
* `conversation_id` references `conversations`

## direct_messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `message_id`  | integer  |not null, indexed, foreign key |
| `conversation_id`  | integer  |not null, indexed, foreign key |
| `direct_message_group_id`  | integer  |not null, indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `member_id` references `users`
* `message_id` references `messages`
* `conversation_id` references `conversations`

## messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `author_id` | integer  |not null, indexed, foreign key |
| `message_body`  | string  |not null |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `author_id` references `users`
* index on `author_id`

## channel_group
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `channel_id` | integer  |not null, indexed, foreign key |
| `member_id` | integer  |not null, indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |

## direct_message_group
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `direct_message_id` | integer  |not null, indexed, foreign key |
| `member_id` | integer  |not null, indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |