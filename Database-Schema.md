![Database Schema](/jujmart/Spot-A-Cloud/blob/main/Wiki-Documentation-Support/Spot-A-Cloud_Database-Diagram2.png?raw=true)

## users 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | varchar | NOT NULL | |
| email | varchar | NOT NULL, UNIQUE | |
| hashedPassword | varchar | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- hasMany `playlists`
- hasMany `followers`
- hasMany `playlist-follows`
- hasMany `songs`

​
## songs
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL| |
| songUrl | varchar(500) | NOT NULL | |
| artist | varchar(50) | NOT NULL, default: "Unknown" | |
| album | varchar(50) | NOT NULL, default: "Unknown" | |
| title | varchar(50) | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `users`
- hasMany `playlist-songs`
- hasMany `song-genres`

​
## playlists
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | |
| title | varchar(50) | NOT NULL | |
| description | varchar | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `users`
- hasMany `playlist-follows`
- hasMany `playlist-songs`
​
## playlist-songs
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| songId | integer | NOT NULL | |
| playlistId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `songs`
- belongsTo `playlists`

## followers
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| userId | integer | NOT NULL | |
| followerId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `users`

## playlist-follows
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| userId | integer | NOT NULL | |
| playlistId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `users`
- belongsTo `playlists`

## song-genres
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| songId | integer | NOT NULL | |
| genreId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `songs`
- belongsTo `genres`

## genre
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | |
| genreName | varchar(25) | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- hasMany `song-genres`