# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photo`
* `POST /api/photos` - create a new photo
* `GET /api/photos` - returns all photos
* `GET /api/photos/:id` - returns one photo
* `PATCH /api/photos/:id` - edits one photo
* `DELETE /api/photos/:id` - deletes one photo

### `album`
* `POST /api/albums` - create a new album
* `GET /api/albums` - returns all albums
* `GET /api/albums/:id` - returns one album
* `PATCH /api/albums/:id` - edits one album
* `DELETE /api/albums/:id` - deletes one album

### `comment`
* `POST /api/photos/:id/comments` - create a new comment for a photo
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

### `tag`
* `POST /api/photos/:id/tags` - create a new tag for a photo
* `PATCH /api/tags/:id` - edits a tag
* `DELETE /api/tags/:id` - deletes a tag