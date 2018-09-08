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
| `subscribeable_type` | string  | not null |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `user_id` references `users`
* `subscribeable_id` references `channels` or `Dms`

## messages (polymorphic)
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `author_id` | integer  |not null, indexed, foreign key |
| `body`  | string  | not null |
| `messageable_id` | integer  |indexed, foreign key |
| `messageable_type` | string  | not null |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `author_id` references `users`
* `maessageable_id` references `channels` or `Dms`
* index on `author_id`

## channels
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  | not null, primary key |
| `name`  | string | not null, indexed |
| `description`  | string |not null|
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* has many messages
* has many subscribers

## direct_messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* has many messages
* has many subscribers