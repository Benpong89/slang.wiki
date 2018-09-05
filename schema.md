# Database Schema
## `users`
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `username`  | string |not null, indexed |
| `email` | string  |not null, indexed, unique |
| `channel_ids` | integer | unique, foreign key |
| `dm_ids` | integer | unique, foreign key |
| `img_url`  | string  |not null |
| `password_digest`  | string  |not null  |
| `session_token` | string  |not null, indexed, unique  |
| `created_at`  | datetime  |not null  |
| `updated_at`  | datetime  |not null |
* `channel_id` references `channels`
* `dm_id` references `direct_messages`
* index on `username, unique: true`
* index on `session_token, unique:true`

## messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `author_id` | integer  |not null, indexed, foreign key |
| `message_type` | string  | not null |
| `message_body`  | string  |not null |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `author_id` references `users`
* index on `author_id`

## channels
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `channel_name`  | string |not null, indexed |
| `member_id` | integer  |not null, indexed, foreign key |
| `message_body`  | string |not null, foreign key|
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `member_id` references `users`
* `message_body` references `messages`
* index on `member_id`

## direct_messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `member_id` | integer  |not null, indexed, foreign key |
| `message_body`  | string |not null, foreign key|
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `member_id` references `users`
* `message_body` references `messages`
* index on `member_id`
