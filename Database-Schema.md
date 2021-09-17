Database Schema

***users***
| **Column Name**   | **data type** | **details**                 |
|-------------------|---------------|-----------------------------|
| `id`              | integer       | null false, primary key     |
| `username`        | string        | null false, indexed, unique |
| `trailname`       | string        |                             |
| `email`           | string        | null false, indexed, unique |
| `password_digest` | string        | null false                  |
| `session_token`   | string        | not false, indexed, unique  |
| `created_at`      | datetime      | not false                   |
| `updated_at`      | datetime      | not false                   |
