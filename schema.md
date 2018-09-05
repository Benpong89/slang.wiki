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

## Livechat
| column name  | data type |details |
| ------------- | ------------- |------------- |
| id  | integer  |not null, primary key |

## channels
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `channel_name`  | string |not null, indexed |
| `member_id` | integer  |not null, indexed, foreign key |
| `channel_body`  | array |not null|
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `member_id` references `users`
* index on `member_id`

## direct_messages
| column name  | data type |details |
| ------------- | ------------- |------------- |
| `id`  | integer  |not null, primary key |
| `member_id` | integer  |not null, indexed, foreign key |
| `message_body`  | array |not null|
| `created_at`  | datetime  |not null |
| `updated_at`  | datetime  |not null |
* `member_id` references `users`
* index on `member_id`
