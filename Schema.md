## `users`

| `Column Name`     | `Data Type` | `Details`                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| name            | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `name, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many: reviewed_items`
* `has_one: cart`

## `items`

| `Column Name` | `Data Type` | `Details`                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| name        | string    | not null, indexed, unique |
| price       | bigint    | not null                  |
| description | string    | not null                  |
| cart_id     | bigint    | indexed                   |
| created_at  | datetime  | not null                  |
| updated_at  | date      | not null                  |

* index on: `name, unique: true`
* index on: `cart_id`
* `belongs_to: cart`
* `has_many: reviews`

## `reviews`

| `Column Name` | `Data Type` | `Details`                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| rating      | int       | not null, min 1, max 5    |
| description | string    |                           |
| author_id   | bigint    | not null, indexed         |
| item_id     | bigint    | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | date      | not null                  |

* index on: `user_id`
* index on: `item_id`
* `belongs_to: author`
* `belongs_to: item`

## `cart`

| `Column Name` | `Data Type` | `Details`                  |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| user_id     | bigint    | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | date      | not null                  |

* index on: `user_id`
* `has_many: items`
* `belongs_to: user`

## `address` (this is a bonus feature for now)
