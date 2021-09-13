# Database Schema 
### schema of the PostgresQL database, which consists of 8 tables storing information on users, songs, albums, playlists, comments, and likes, and the interactions between them.

## Tables in Database

### Users
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| username  | varchar(25)  | not null, unique |
| hashedPassword  | varchar  | not null |
| email  | varchar(50)  | not null, unique |

### Comments
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key|
| userId | int | not null, primary key |
| songId | int | not null |
| body | text | not null |

* foreign key songId references Songs.id
* foreign key userId reference Users.id

### Albums
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| userId | int | not null|
| title | varchar(20) | not null |
| imageURL | text | not null |

* foreign key userId references Users.id

### Playlists
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| userId | int | not null |
| name | varchar(100) | not null |
| albumUrl | text | not null |

* foreign key userId references Users.id

### Songs
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| userId | int | not null |
| albumId | int | not null |
| songURL | text | not null |
| title | varchar(100) | not null |

* foreign key userId references Users.id
* foreign key albumId reference Albums.id

### SongLikes
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| songId | int | not null, primary key |
| userId | int | not null, primary key |

* foreign key userId references Users.id
* foreign key songId references Songs.id

### PlaylistConnection
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| playlistId | int | not null |
| songId | int | not null |

* foreign key playlistId references Playlists.id
* foreign key songId references Songs.id

### PlaylistLikes
| column name | data type | details |
|---|---|---|
| id | int | not null, primary key |
| playlistId| int | not null, primary key |
| userId | int | not null, primary key |

* foreign key playlistId references Playlists.id
* foreign key userId reference Users.id

## Visual representation

![Database Diagram visual](https://github.com/goldeneye5671/list-fix/blob/main/DBDIAGRAM.png)In progress