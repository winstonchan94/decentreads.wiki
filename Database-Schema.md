# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
## `books`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`               | string    | not null                       |
| `description`        | text      | not null |
| `image_url`          | string    | not null |
| `publish_date`       | datetime    | not null | 
| `author_id`          | integer   | (probably not null, will just need to seed every author as a user), indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text    | not null                       |
| `book_id`            | integer   | not null, foreign key |
| `user_id`            | integer   | not null, foreign key |
| `rating`             | integer | not null |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
## `shelves` 
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `user_id`            | integer   | not null, foreign key          |
## `shelvings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `book_id`            | integer   | not null, foreign key          |
| `shelf_id`           | integer   | not null, foreign key          |