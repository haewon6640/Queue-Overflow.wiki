## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many questions`
- `has_many votes`

## `questions`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `title`     | string    | not null                       |
| `body`      | text      | not null                       |
| `asker_id`  | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `asker_id` references `users`
- index on `asker_id`
- `belongs_to asker`

## `votes` (up/down vote)

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `voter_id`    | integer   | not null, indexed, foreign key |
| `question_id` | integer   | not null, indexed, foreign key |
| `vote`        | boolean   | not null                       |

- `voter_id` references `users`
- `question_id` references `questions`
- `vote` is set to `true` when upvoted and `false` when downvoted
- index on `[:voter_id, :question_id], unique: true`
- `belongs_to question`
- `belongs to user`

