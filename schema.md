# Postgres Database Schema

## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_digest  | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Routes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| location_data     | array   | not null          |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* user_id will link to users table
* index on user_id

## Workouts

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| user_id          | integer   | not null              |
| route_id         | integer   | not null              |
| workout_type     | string    | not null              |
| duration         | integer   | not null              |
| elevation_change | integer   | not null              |
| date             | datetime  | not null              |
| distance         | integer   | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

* user_id will link to users table
* route_id will link to routes table
* index on user_id
* index on route_id