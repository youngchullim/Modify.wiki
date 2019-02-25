# Backend Routes

## HTML
* `GET` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - create a user (sign up)
* `GET /api/users/:user_id` - show a user (user info)

  * ???`PATCH /api/users/:user_id` - update a user (user info)
  * ???`DELETE /api/users/:user_id` - destroy a user (delete account)

--------------------------------------------------------
### `session`
* `POST /api/session` - create a session (log in)
* `DELETE /api/session` - destroy a session (log out)

---------------------------------------------------------
### `playlist_users` ???
* `GET /api/playlist_users` - show all users from on playlist / show all playlists from one user
* `POST /api/playlist_users` - add a playlist to user's library / add a user to playlist's follows
* `GET /api/playlist_users/:playlist_users_id` - show one user from one playlist / show one playlist from one user
* `DELETE /api/playlist_users/:playlist_users_id` - remove a playlist from user's library / removes a user from playlist's follows

---------------------------------------------------------
### `playlists` 
* `GET /api/playlists` - index all playlists
* `POST /api/playlists` - create a new playlist
* `GET /api/playlists/:playlist_id` - show current(:playlist_id) playlist
* `PATCH /api/playlists/:playlist_id` - update current(:playlist_id) playlist
* `DELETE /api/playlist/:playlist_id` - destroy a playlist

---------------------------------------------------------
### `playlist_songs` ??? 
* `GET /api/playlist_songs` - show all songs for one playlist / (show all playlists for one song)
* `POST /api/playlist_songs` - add a song to a playlist 
* `GET /api/playlist_songs/:playlist_songs_id`- show one song from one playlist / show one playlist from one song
* `DELETE /api/playlist_songs/:playlist_songs_id` - remove a song from a playlist'

---------------------------------------------------------
### `songs`
* `GET /api/songs` - index all songs
* `GET /api/songs/:songs_id` - show current song

---------------------------------------------------------
### `songs_users`
* `GET /api/songs_users` - index all songs that belongs to current user (Library/songs)
* `POST /api/songs_users` - add a song to user's library
* `GET /api/songs_users/:songs_users_id` - show one song in user's library
* `DELETE /api/songs_users/:songs_users_id` - remove a song for user's library

---------------------------------------------------------
### `artists_users`
* `GET /api/artists_users` - index all artists that belongs to current user (Library/artists)
* `POST /api/artists_users` - add an artist to user's library
* `GET /api/artists_users/:artists_users_id` - show one artist in user's library
* `DELETE /api/artists_users/:artists_users_id` - remove an artist in user's library

---------------------------------------------------------
### `artists`
* `GET /api/artists` - index all artists
* `GET /api/artists/:artists_id` - show current artist

---------------------------------------------------------
### `artists_songs`
* `GET /api/artists_songs` - index all songs with one artist / index all artists with one song
* `GET /api/artists_songs/:artists_songs_id` - show one song from one artist / show one artist from one song

---------------------------------------------------------
### `albums_users`
* `GET /api/albums_users` - index all albums that belongs to current user (Library/albums)
* `POST /api/albums_users` - add an album to user's library
* `GET /api/albums_users/:albums_users_id` - show one album in user's library
* `DELETE /api/albums_users/:albums_users_id` - remove an album in user's library

---------------------------------------------------------
### `albums`
* `GET /api/albums` - index all albums
* `GET /api/albums/:albums_id` - show current album

---------------------------------------------------------
### `albums_artists`
* `GET /api/albums_artists` - index all albums with one artist / index all artists with one album
* `GET /api/albums_artists/:albums_artists_id` - show one album from one artist / show one artist from one album

---------------------------------------------------------
### `albums_songs`
* `GET /api/albums_songs` - index all songs with one album / index all albums with one song
* `GET /api/albums_songs/:albums_songs_id` - show one song from one album / show one album from one song




