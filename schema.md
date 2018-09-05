# Database Schema
## users
| id  | integer |details |
| ------------- | ------------- |------------- |
| username  | string |not null, indexed |
| email | string  |not null, indexed, unique |
| img_url  | string  |not null |
| password_digest  | string  |not null  |
| session_token | string  |not null, indexed, unique  |
| created_at  | datetime  |not null  |
| updated_at  | datetime  |not null |

username	string	not null, indexed
email	string	not null, indexed, unique
img_url	string	not null
password_digest	string	not null
session_token	string	not null, indexed, unique
created_at	datetime	not null
updated_at	datetime	not null