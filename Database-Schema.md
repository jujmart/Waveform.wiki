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
- belongsTo `Users`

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
​
## playlist-songs
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| songId | integer | NOT NULL | |
| playlistId | integer | NOT NULL | |
| userId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations

## followers
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| userId | integer | NOT NULL | |
| followerId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations

## playlist-follows
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| userId | integer | NOT NULL | |
| playlistId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations

## song-genres
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| songId | integer | NOT NULL | |
| genreId | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations

## genre
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | |
| genreName | varchar(25) | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations