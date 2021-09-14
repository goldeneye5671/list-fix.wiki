# Songs
```GET /api/songs```
* Get all songs in DB

```POST /api/songs```
* Post a song to the db

```GET /api/songs/:songID```
* get song by id

```PUT /api/songs/:songID```
* change song info

```DELETE /api/songs/:songID```
* delete song by id

# Users

```GET /api/users```
* gets all users in the db

```POST /api/users```
* creates a new user

```PUT /api/users```
* updates a user's info

```GET /api/users/:userId```
* gets all of a user's info

```GET /api/users/:userId/songs```
* gets all of a user's songs

```GET /api/users/:userId/albums```
* gets all of a user's albums

# Playlists

```GET /api/playlists```
* gets all playlists in db

```POST /api/playlists```
* Creates a new playlist

```GET /api/playlist/:playlistID```
* Get a playlist by id

```PUT /api/playlist/:playlistID```
* update a playlist info

```DELETE /api/playlist/:playlistID/song/:songID```
* delete a song in a playlist

```DELETE /api/playlist/:playlistID```
* delete an entire playlist

# Comments

```GET /api/comments/:commentID```
* Gets a comment with a given id

```GET /api/songs/:songID/comments```
* Gets all comments for a song

```POST /api/comments```
* Creates a new comment

```PUT /api/comments/:commentId```
* updates a comment with the given id

```DELETE /api/comments/:commentId```
* updates a comment with the given id

