**Schema**
## `users`
| **column name** | **data type**  | **details**  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `username`  |  string | not null, unique, indexed  |   
| `session_token`  | string  | not null, indexed, unique  |   
| `password_digest`  |  string | not null  |
| `created_at`  |  datetime | not null  |
| `updated_at`  |  datetime | not null  |


## `photos`
| **column name** | **data type**  | **details**  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `title`  |  string | not null, unique, indexed  |   
| `user_id`  | integer  | foreign key, not null  |   
| `description`  |  string | not null  |
| `created_at`  |  datetime | not null  |
| `updated_at`  |  datetime | not null  |

## `follows`
| **column name** | **data type**  | **details**  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `user_id`  | integer  | foreign key, not null  |
| `photo_id`  | integer  | foreign key, not null  |
| `created_at`  |  datetime | not null  |
| `updated_at`  |  datetime | not null  |   