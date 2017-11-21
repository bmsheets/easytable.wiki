# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| img_url         | string    | optional                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `restaurants`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| city        | string    | not null, indexed     |
| state       | string    | optional              |
| country     | string    | not null              |
| address     | string    | not null              |
| capacity    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `reservations`
| column name   | data type |  details              |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| time          | datetime  | not null              |
| num_guests    | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

## `reviews`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| author_id     | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| body          | text      | not null              |
| food          | integer   | not null              |
| ambiance      | integer   | not null              |
| service       | integer   | not null              |
| value         | integer   | not null              |

## `favorites`
| colunm name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |