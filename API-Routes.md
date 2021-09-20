# Songs
```GET /api/songs```
* Get all songs in DB

```POST /api/songs```
* Post a song to the db

```GET /api/songs/:songID```
* get song by id

```PUT /api/songs/```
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

