Welcome to the VibeSky wiki!

# Routes 

## HTML 
+ `GET / StaticPagesController#root`

## API Endpoints 
### `users`
- `GET /api/users/:user_id` - get user info
- `PATCH /api/users/:user_id` - update info 
- `POST /api/users` - create new user 
### `session`
- `POST /api/session` - login 
- `DELETE /api/session` - logout 
### `tracks`
- `GET /api/tracks` - get track index 
- GET `/api/tracks/:track_id` - get specific track
- POST `/api/tracks` - post a new song 
- GET `/api/tracks/:track_id/edit` - edit specific track via track form 
- PATCH `/api/tracks/:track_id` - Update specific track
- DELETE `/api/track/:track_id` - delete specific track 
### `comments` 
- POST `/api/tracks/:id/comments` - post a comment on track
- PATCH `/api/comments/:id` - edit a comment on a track 
- DELETE `/api/comments/:id` - delete a comment
## `likes`
- POST `/api/likes` - like a comment on a track 
- DELETE `/api/likes/:id` - delete a like on a track

## Frontend Routes 
- /
- /login 
- /signup 
- /tracks
- /tracks/new 
- /tracks/:trackId 
- /user/:userId 
