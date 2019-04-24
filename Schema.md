## `Users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| username      | string    | not null, indexed, unique |
| password      | string    | not null                  |
| session_token | string    | not null, indexed, unique |
| phone_number  | string    |                           |
| isMale        | boolean   | not null                  |

## `Friends`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| friend_id   | integer   | not null, indexed     |

## `Posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| body        | text      | not null              |
| user_id     | integer   | not null, indexed     |

## `Comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| user_id     | integer   | not null, indexed     |

## `Likes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |

## `Post-Likes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| post_id     | integer   | not null, indexed     |
| like_id     | integer   | not null, indexed     |

## `Comment-Likes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| comment_id  | integer   | not null, indexed     |
| like_id     | integer   | not null, indexed     |