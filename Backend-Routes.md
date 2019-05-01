# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed posts and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `posts`
* `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
* `GET /api/posts/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post
### `comments`
* `GET /api/:commentable_type/:commentable_id/comments` - returns relevant comments for post, photo, album, or comment depending on url (filtered by `data`/`params`)
* `GET /api/:commentable_type/:commentable_id/comments/:id` - returns a comment for post, photo, album, or comment depending on url
* `POST /api/:commentable_type/:commentable_id/comments` - creates a comment for post, photo, album, or comment depending on url
* `PATCH /api/:commentable_type/:commentable_id/comments/:id` - edit a comment for post, photo, album, or comment depending on url
* `DELETE /api/:commentable_type/:commentable_id/comments/:id` - remove a comment from post, photo, album, or comment depending on url
### `pictures`
* `GET /api/pictures` - returns relevant pictures (filtered by `data`/`params`)
* `GET /api/pictures/:id` - returns a picture
* `POST /api/pictures` - creates a picture
* `PATCH /api/pictures/:id` - edit a picture
* `DELETE /api/pictures/:id` - remove a picture
### `albums`
* `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
* `GET /api/albums/:id` - returns a album
* `POST /api/albums` - creates a album
* `PATCH /api/albums/:id` - edit a album
* `DELETE /api/albums/:id` - remove a album
### `likes`
* `POST /api/:likeable_type/:likeable_id/likes` - Like a post, comment, photo, or album depending on route
* `DELETE /api/:likeable_type/:likeable_id/likes` - Unlike a post, comment, photo, or album depending on route