## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, null: false unique: true`
- index on `session_token, unique: true`
- `has_many questions`
- `has_many votes`

## `posts`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `body`       | text      | not null                       |
| `poster_id`   | integer   | not null, indexed, foreign key |
| `parent_post_id`| integer   | indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `poster_id` references `users`
- `parent_post_id` references `posts`
- index on `poster_id`
- `belongs_to asker`

## `comments`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `commenter_id`      | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key           |
| `parent_comment_id` | integer   | indexed, foreign key           |

- `commenter_id` references `users`
- `post_id` references `posts`
- `parent_comment_id` references `comments`
- index on `commenter_id`,`post_id`,`parent_comment_id`
- `belongs_to asker`

## `votes` (up/down vote)

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `voter_id`    | integer   | not null, indexed, foreign key |
| `post_id` | integer   | not null, indexed, foreign key |
| `vote`        | boolean   | not null                       |

- `voter_id` references `users`
- `post_id` references `questions`
- `vote` is set to `true` when upvoted and `false` when downvoted
- index on `[:voter_id, :post_id], unique: true`
- `belongs_to question`
- `belongs to user`

