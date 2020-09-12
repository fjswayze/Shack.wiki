# Postgres Database Schema 

### users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| channels        | integer   | not null, indexed         |
| direct messages | integer   | not null, indexed         |
| profile picture | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| status          | string    |                           |
| title           | string    |                           |