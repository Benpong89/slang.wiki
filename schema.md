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

## subscriptions (polymorphic)
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `user_id` | integer  |not null, indexed, foreign key |
| `subscribeable_id` | integer  |indexed, foreign key |
| `subscribeable_type` | string  |indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `user_id` references `users`
* `channel_id` references `channels`
* `direct_message_id` references `direct_messages`
* `message_id` references `messages`

## messages (polymorphic)
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `author_id` | integer  |not null, indexed, foreign key |
| `message_body`  | string  |not null |
| `messageable_id` | integer  |indexed, foreign key |
| `messageable_type` | string  |indexed, foreign key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `author_id` references `users`
* index on `author_id`

## channels
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `name`  | string |not null, indexed |
| `description`  | string |not null, indexed |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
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