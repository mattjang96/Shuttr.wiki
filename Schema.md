# Users
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `fname`          | string    | not null                  |
| `lname`          | string    | not null                  |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# Photos
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| description | string    |                                |
| owner_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* index on owner_id

