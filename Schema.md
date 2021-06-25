## `users`

| **column name**     | **data type** |**details**        |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at `     | datetime  | not null                  |

* Indexed on `username, unique: true`
* Indexed on `email, unique: true`
* Indexed on `session_token, unique: true`

## `pins`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key|
| `title`         | string        | not null, indexed         |
| `user_id`       | integer       | not null, indexed, foreign key|
| `image_url`     | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `user_id` on `users`
* Indexed on `user_id`
* Indexed on `title`

## `boards`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed, unique      |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `user_id` on `users`
* Indexed on `user_id`
* Indexed on `title`

## `saves`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `pin_id`        | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `user_id` on `users`
* `pin_id` on `pins`
* Indexed on `user_id`
* Indexed on `pin_id`

## `follows_users`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `follower_id`   | integer       | not null, indexed, foreign key |
| `followed_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `follower_id` on `users`
* `followed_id` on `users`
* Indexed on `follower_id`
* Indexed on `followed_id`

## `follows_boards`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `follower_id`   | integer       | not null, indexed, foreign key |
| `board_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `follower_id` on `users`
* `board_id` on `boards`
* Indexed on `follower_id`
* Indexed on `board_id`

_note: table names and column names among other things are subject to change_