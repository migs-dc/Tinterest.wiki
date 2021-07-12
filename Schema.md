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
* has many pins, boards, saves, followers and followees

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
* belongs to user, belongs to board
* has many saves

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
* belongs to user
* has many pins, has many saves

## `pins_tables`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `board_id`      | integer       | not null, indexed, foreign key |
| `pin_id`        | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `board_id` on `boards`
* `pin_id` on `pins`
* Indexed on `board_id`
* Indexed on `pin_id`

## `user_pins`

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
* belongs to user
* belongs to pin

## `follows`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `follower_id`   | integer       | not null, indexed, foreign key |
| `followee_id`   | integer       | not null, indexed, foreign key |
| `type`          | string        | not null, indexed              |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `follower_id` on `users`
* `followee_id` on `users` or `boards`
* Indexed on `follower_id`
* Indexed on `followee_id`
* belongs to user
* belongs to board