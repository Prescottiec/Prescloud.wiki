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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `tracks`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key, unique |
| `title`       | string        |   not null |
| `artist_id`   | integer       |   not null, indexed, foreign key |
| `album_id`    | integer       |   indexed, foreign key |
| `created_at`  | datetime      |   not null |
| `updated_at`  | datetime      |   not null |

* index on `artist_id`
* index on `album_id`

# `albums`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key, unique |
| `title`       | string        |   not null |
| `track_id`    | integer       |   not null, indexed, foreign key |
| `artist_id`   | integer       |   not null, indexed, foreign key |
| `created_at`  | datetime      |   not null |
| `updated_at`  | datetime      |   not null |

* index on `artist_id`
* index on `track_id`

# `likes`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key, unique |
| `body`        | text          |   not null |
| `user_id`     | integer       |  not null, indexed, foreign key  |
| `track_id`    | integer       |   not null, indexed, foreign key |
| `created_at`  | datetime      |   not null |
| `updated_at`  | datetime      |   not null |

* index on `user_id`
* index on `track_id`

# `comments`

| Column        | Datatype      | Details |
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key, unique |
| `body`        | text          |   not null |
| `user_id`     | integer       |  not null, indexed, foreign key  |
| `track_id`     | integer       |   not null, indexed, foreign key |
| `created_at`  | datetime      |   not null |
| `updated_at`  | datetime      |   not null |

* index on `user_id`
* index on `track_id`