# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users/:id` - returns the user information of displayed songs and comments
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `tracks`
* `GET /api/tracks` - retrieves relevant tracks
* `GET /api/tracks/:id` - retrieves track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edits a track
* `DELETE /api/tracks/:id` - removes a track
## `comments`
* `GET /api/comments`
* `POST /api/comments`