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

### `playlist_users` @@@ - X
* `GET /api/playlist_users` - show all users from on playlist / show all playlists from one user
* `POST /api/playlist_users` - add a playlist to user's library / add a user to playlist's follows
* `GET /api/playlist_users/:playlist_users_id` - show one user from one playlist / show one playlist from one user
* `DELETE /api/playlist_users/:playlist_users_id` - remove a playlist from user's library / removes a user from playlist's follows

---------------------------------------------------------

### `playlist_songs` @@@ - X
* `GET /api/playlist_songs` - show all songs for one playlist / (show all playlists for one song)
* `POST /api/playlist_songs` - add a song to a playlist 
* `GET /api/playlist_songs/:playlist_songs_id`- show one song from one playlist / show one playlist from one song
* `DELETE /api/playlist_songs/:playlist_songs_id` - remove a song from a playlist'

---------------------------------------------------------