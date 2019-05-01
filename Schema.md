# Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| date_of_birth   | date      | not null                  |
| gender          | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on email, unique: true
* index on session_token, unique: true
## `friends`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| pending     | boolean   | not null              |
| user_id     | integer   | not null, indexed     |
| friend_id   | integer   | not null, indexed     |
* user_id references users
* friend_id references users
* index on [:friend_id, :user_id], unique: true
* index on :user_id
## `posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | not nul               |
| user_id     | integer   | not null, indexed     |
* user_id references users
* index on user_id
## `comments`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| body             | text      | not nul                        |
| user_id          | integer   | not null, indexed              |
| commentable_type | string    | not null, indexed, polymorphic |
| commentable_id   | integer   | not null, indexed, polymorphic |
* user_id references users
* index on user_id
* index commentable_type -> polymorphic so it can belong to posts and photos 
* index commentable_id -> polymorphic so it can belong to posts and photos 
## `likes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed              |
| likeable_type | string    | not null, indexed, polymorphic |
| likeable_id   | integer   | not null, indexed, polymorphic |
* user_id references users
* index on user_id
* index likeable_type -> polymorphic so it can belong to posts, comments, and photos 
* index likeable_id -> polymorphic so it can belong to posts, comments, and photos
## `pictures`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| album_id    | integer   | not null, indexex     |
* user_id references users
* index on user_id
* album_id references albums
* index on album_id
## `albums`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
* user_id references users
* index on user_id