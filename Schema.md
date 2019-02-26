# Database Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true
-------------------------------------------------------------------


## `songs`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `year`          | integer       | not null                       |
| `genre`         | string        | not null, indexed              |
| `albums_id`     | references    | not null, indexed, foreign key |

* `albums_id` references `albums`

* index on `title`
* index on `genre`
* index on `albums_id`
-------------------------------------------------------------------


## `albums`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `year`          | integer       | not null, indexed              |
| `artists_id`    | references    | not null, indexed, foreign key |

* `artists_id` references `artists`

* index on `title`
* index on `year`
* index on `artists_id`
-------------------------------------------------------------------


## `artists`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `biography`     | text          | not null              |


* index on `name`
-------------------------------------------------------------------


## `playlists`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `private`       | boolean       | not null              |

* index on `name`
-------------------------------------------------------------------


## `playlists_users`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlists_id`  | references    | not null, indexed, foreign key |
| `users_id`      | references    | not null, indexed, foreign key |

* `playlists_id` references `playlists`
* `users_id` references `users`

* index on `playlists_id`
* index on `users_id`
-------------------------------------------------------------------


## `playlist_songs`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlists_id`  | references    | not null, indexed, foreign key |
| `songs_id`      | references    | not null, indexed, foreign key |

* `playlists_id` references `playlists`
* `songs_id` references `songs`

* index on `playlists_id`
* index on `songs_id`
-------------------------------------------------------------------


## `songs_users`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `songs_id`      | references    | not null, indexed, foreign key |
| `users_id`      | references    | not null, indexed, foreign key |

* `songs_id` references `songs`
* `users_id` references `users`

* index on `songs_id`
* index on `users_id`
-------------------------------------------------------------------


## `albums_users`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `albums_id`     | references    | not null, indexed, foreign key |
| `users_id`      | references    | not null, indexed, foreign key |

* `albums_id` references `albums`
* `users_id` references `users`

* index on `albums_id`
* index on `users_id`
-------------------------------------------------------------------


## `artists_users`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `artists_id`    | references    | not null, indexed, foreign key |
| `users_id`      | references    | not null, indexed, foreign key |

* `artists_id` references `artists`
* `users_id` references `users`

* index on `artists_id`
* index on `users_id`
-------------------------------------------------------------------