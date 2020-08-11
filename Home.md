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
| `img_url`  |  string | not null  | 
| `created_at`  |  datetime | not null  |
| `updated_at`  |  datetime | not null  |

## `follows`
| **column name** | **data type**  | **details**  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `user_id`  | integer  | foreign key, not null  |
| `created_at`  |  datetime | not null  |
| `updated_at`  |  datetime | not null  |   




**Sample State**


```{ `
    `"users": { `
        `5: {"id": 5, `
            `"username": "fordPrefect42", `
            `"password_digest": "a2$lpzQ2IPyYrr1ZkOoFcKhe.YoMuoO3hV8Cu08NokHK6t7Rba861lS", `
            `"session_token": "0_p_AXtlOmPQjKWJry94Eg", `
            `}, `
        `143: {"id": 143, `
            `"username": "michewakka", `
            `"password_digest": "a2$/40gsy9oHNANSVu.vWhIquNFTixkA1bnG6VFofkJmh6xtV9quZgYC", `
            `"session_token": "olAvs22FVW7mW7-NDy9QCg", `
            `}, `
        `17: {"id": 17, `
            `"username": "n8gallagher", `
            `"password_digest": "a2$UUZQNbnsHAe4ohF1YfiyOuDn2fmpV7wVttLtQ/woW6pzDPaMB/D2K", `
            `"session_token": "vjuc-eUZ48HrXDDIQy7oKg", `
            `} `
    `} "photos": { `
        `1889: {"id": 1889, `
            `"title": "rain on green hilltops", `
            `"description": "heavy downpour over the rocky mountains in spring", `
            `"user_id": 204, `
            `"img_url": "https://s3.amazonaws.com/bucket/path/image.png" } `
        `1: {"id": 1, `
            `"title": "xor", `
            `"description": "abstract lighting on wall", `
            `"user_id": 2, "img_url": "https://s3.amazonaws.com/bucket/path/image.png" `
        `}`

    `}`

`}`
