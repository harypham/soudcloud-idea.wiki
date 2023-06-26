
## Database Schema 

### ` Users `
| column | datatype| details | 
| ------------- |:-------------:| -----:|
| `id`  | integer | not null, primary key | 
| `username` | string | not null, indexed, unique | 
| `email` | string | not null, indexed, unique
|`img_url` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique|
+ index on `username, unique: true`
+ index on `session_token, unique: true`

### `Tracks` 

| column | datatype| details | 
| ------------- |:-------------:| -----:|
| `id`  | integer | not null, primary key | 
| `title` | string | not null | 
| `description` | string | not null |
|`img_url` | string | not null |
| `uploader_id` | integer | not null, foreign key |
| `track_url` | string | not null, unique |
+ `uploader_id` references `users`
+ index on `uploader_id`
+ index on `track_url`

### `Comments`

| column | datatype| details | 
| ------------- |:-------------:| -----:|
| `id`  | integer | not null, primary key | 
| `body` | string | not null  | 
| `user_id` | integer | not null, foreign key |
| `track_id` | string | not null, foreign key |
+ index on `user_id, unique: true`
+ index on `track_id`
### `Likes`

| column | datatype| details | 
| ------------- |:-------------:| -----:|
| `id`  | integer | not null, primary key | 
| `liker_id` | integer | not null, foreign key |
| `track_id` | integer | not null, foreign key |
+ `liker_id` references `users`
+ index on `[:user_id, :track_id], unique: true`
+ index on `user_id, unique: true`
