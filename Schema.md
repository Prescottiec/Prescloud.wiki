# `users`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, unique |
| `username`      | string      |   not null, indexed, unique |
| `email`      | string      |   not null, indexed, unique |
| `password_digest` | string      |   not null |
| `session_token`      | string      |   not null, indexed, unique |
| `created_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

# `songs`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, unique |
| `title`      | string      |   not null |
| `img_url`      | string      |    |
| `artist_id` | integer      |   not null, indexed, foreign key |
| `album_id`      | integer      |    |
| `created_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

# `comments`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, unique |
| `body`      | text      |   not null |
| `author_id`      | integer      |  not null, indexed, foreign key  |
| `track_id` | integer      |   not null, indexed, foreign key |
| `created_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |