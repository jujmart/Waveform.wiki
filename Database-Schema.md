![Database Schema](/jujmart/Spot-A-Cloud/blob/main/Wiki-Documentation-Support/Spot-A-Cloud_Database-Diagram.png?raw=true)

## users 
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| id              | integer       | NOT NULL                            | PK  |
| username        | varchar(30)   | NOT NULL, UNIQUE                    |     |
| email           | varchar(256)  | NOT NULL, UNIQUE                    |     |
| hashedPassword  | binary string | NOT NULL                            |     |
| profilePhotoUrl | varchar(500)  | NOT NULL, DEFAULT: "UnknownUser.png"|     |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has multiple `playlists`
- has multiple `followers`
- has multiple `playlist-follows`
- has multiple `songs`

​
## songs
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| id              | integer       | NOT NULL                            | PK  |
| userId          | integer       | NOT NULL                            | FK  |
| songUrl         | varchar(500)  | NOT NULL                            |     |
| artist          | varchar(50)   | NOT NULL, DEFAULT: "Unknown", INDEX |     |
| album           | varchar(50)   | NOT NULL, DEFAULT: "Unknown", INDEX |     |
| albumImageUrl   | varchar(500)  | NOT NULL, DEFAULT: "BlankImage.png" |     |
| title           | varchar(50)   | NOT NULL, INDEX                     |     |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `users`
- has multiple `playlist-songs`
- has multiple `song-genres`

​
## playlists
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| id              | integer       | NOT NULL                            | PK  |
| userId          | integer       | NOT NULL                            | FK  |
| title           | varchar(50)   | NOT NULL, INDEX                     |     |
| description     | varchar       |                                     |     |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `users`
- has multiple `playlist-follows`
- has multiple `playlist-songs`
​
## playlist-songs
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| songId          | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| playlistId      | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `songs`
- has single `playlists`

## followers
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| userId          | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| followerId      | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `users`

## playlist-follows
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| userId          | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| playlistId      | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `users`
- has single `playlists`

## song-genres
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| songId          | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| genreId         | integer       | NOT NULL, COMPOSITE UNIQUE INDEX    | FK  |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has single `songs`
- has single `genres`

## genres
| column name     | data type     | details                             | key |
| --------------- | ------------- | ----------------------------------- | --- |
| id              | integer       | NOT NULL                            | PK  |
| genreName       | varchar(25)   | NOT NULL, UNIQUE                    |     |
| createdAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
| updatedAt       | timestampz    | NOT NULL, DEFAULT: NOW              |     |
​
### SQLAlchemy Relationships
- has multiple `song-genres`