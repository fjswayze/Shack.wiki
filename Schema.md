# Postgres Database Schema 

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email  `         | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token `  | string    | not null, indexed, unique |
| `channels`        | integer   | not null, indexed         |
| `direct messages` | integer   | not null, indexed         |
| `profile picture` | integer   | not null                  |
| `status`          | string    |                           |
| `title`           | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true `
* index on `email, unique: true`
* index on `session_token, unique: true`

## `messages`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | string    | not null                       |
| user_id           | string    | not null, foreign key, indexed |
| parent_message_id | integer   | not null, foreign key, indexed |
| body              | string    | not null                       |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on `author_id`
* index on `parent_message_id`
* `author_id` references `users`
* `parent_message_id` references `messages`

## `channels`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `direct message`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `reactions`


| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| message_id  | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* index on `message_id`
* index on `author_id`

## `profile pictures`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| url         | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |

* `user_id` references `users`

## `reaction pictures`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| url         | string    | not null                       |
| reaction_id | integer   | not null, indexed, foreign key |

* `reaction_id` references `reactions`

