# Backend Routes

## HTML
* `GET` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - create a user (sign up)
* `GET /api/users/:user_id` - show a user (user info)

--------------------------------------------------------
### `session`
* `POST /api/session` - create a session (log in)
* `DELETE /api/session` - destroy a session (log out)

---------------------------------------------------------
### `songs`
* `GET /api/songs` - index all songs
* `GET /api/songs/:songs_id` - show current song

---------------------------------------------------------

### `playlists` 
* `GET /api/playlists` - index all playlists
* `POST /api/playlists` - create a new playlist
* `GET /api/playlists/:playlist_id` - show current(:playlist_id) playlist
* `PATCH /api/playlists/:playlist_id` - update current(:playlist_id) playlist
* `DELETE /api/playlist/:playlist_id` - destroy a playlist

---------------------------------------------------------