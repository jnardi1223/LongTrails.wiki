# Database Schema

# `users`
| **Column Name**   | **data type** | **details**                 |
|-------------------|---------------|-----------------------------|
| `id`              | integer       | null false, primary key     |
| `first_name`      | string        | null false, indexed, unique |
| `last_name        | string        | null false, indexed, unique |
| `email`           | string        | null false, indexed, unique |
| `password_digest` | string        | null false                  |
| `session_token`   | string        | not false, indexed, unique  |
| `created_at`      | datetime      | not false                   |
| `updated_at`      | datetime      | not false                   |

* index on username, unique: true
* index on session_token, unique: true


# `trails`

| **Column Name**  | **data type** | **details**                 |
|------------------|---------------|-----------------------------|
| `id`             | integer       | null false, primary key     |
| `trail_name`     | string        | null false, indexed, unique |
| `summary`        | text          | not false                   |
| `length`         | string        | null false                  |
| `elevation_gain` | integer       | null false                  |
| `difficulty`     | string        | null false                  |
| `route_type`     | string        | null false                  |
| `park_id`        | integer       | null false                  |
| `created_at`     | datetime      | not false                   |
| `updated_at`     | datetime      | not false                   |

* index on park_id
* park_id references the parks table
* index on name, unique: true 

# `parks`

| **Column Name**     | **data type** | **details**                 |
|---------------------|---------------|-----------------------------|
| `id`                | integer       | null false, primary key     |
| `park_name`         | string        | null false, indexed, unique |
| `state`             | string        | not false                   |
| `town`              | string        | null false                  |
| `description`       | integer       | null false                  |
| `park_type`         | string        | null false                  |
| `highest_elevation` | integer       | null false                  |
| `created_at`        | datetime      | not false                   |
| `updated_at`        | datetime      | not false                   |

* index on park_name 

# `reviews`

| **Column Name** | **data type** | **details**             |
|-----------------|---------------|-------------------------|
| `id`            | integer       | null false, primary key |
| `post_date`     | datetime      | null false              |
| `hike_date`     | datetime      | null false              |
| `rating`        | integer       | null false              |
| `review`        | text          | null false              |
| `user_id`       | integer       | null false              |
| `trail_id`      | integer       | null false              |
| `created_at`    | datetime      | not false               |
| `updated_at`    | datetime      | not false               |

* user_id references users table 
* park_id references parks table 

# `photos`

| **Column Name** | **data type** | **details**             |
|-----------------|---------------|-------------------------|
| `id`            | integer       | null false, primary key |
| `photo_date`    | datetime      | null false              |
| `hike_date`     | datetime      | null false              |
| `caption`       | text          | null false              |
| `user_id`       | integer       | null false              |
| `trail_id`      | integer       | null false              |
| `created_at`    | datetime      | not false               |
| `updated_at`    | datetime      | not false               |

* user_id references users table 
* trail_id references trails table
