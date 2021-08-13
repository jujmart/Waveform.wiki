## Users

### Sign Up
* I currently don't have an account so I want to fill out the signup form to become a registered user
  * On the sign up page, I would like to:
    * Input my username, email, and password in a clearly laid out form
    * Be logged in after I successfully complete the form and sign up
    * Be able to navigate the site while remaining signed in
  * If I input incorrect sign up information on the form:
    * I would like the website to tell me which pieces of information were incorrect and why
    * I would like the information I put into the input fields to remain except for my password, so that I don't have to re-enter valid information

### Log In
* As a registered user, I would like to sign in to my account on the website log in page
  * On the log in page, I would like to:
    * Be able to enter my username and password on a clearly laid out form
    * Be logged in after a successful completion of the form
    * Be able to navigate the site while remaining signed in
  * If I input incorrect log in information on the form:
    * I would like the website to tell me which pieces of information were incorrect and why
    * I would like the information I put into the input fields to remain except for my password, so that I don't have to re-enter valid information

### Demo User
* As an unregistered and unauthorized user, I would like to have guest access without signing up or logging in.
  * On the sign up and login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user
    * Once I am authorized as the Demo User, I have the full ability to test the site's features and functionality without entering credentials.

### Log Out
* As a logged in user, I would like to be able to log out using an easy to find button on the navigation bar
  * While on any page of the website, I can log out of my account and be redirected to the main page where I can see the most recent posts on the website

## Songs

### Upload A Song

* As a logged in user, I want to be able to upload a song.
  * When I'm on the `/new-song` page:
    * I can upload a new song with appropriate information.

### Viewing/Playing Song Information

* As a logged in _or_ logged out user, I want to be able to view a selection of songs.
  * When I'm on the `/songs` page:
    * I can view all posted songs.

* As a logged in _or_ logged out user, I want to be able to view a specific song and its associated comments and associated playlists.
  * When I'm on the `/song/:id` page:
    * I can view the content of the song, as well as the associated playlists and comments.
      * As well as being able to play that song in the player on every page

### Updating Songs

* As a logged in user, I want to be able to edit my song by clicking an Edit button associated with the song anywhere that song appears.
  * When I'm on the `/songs`, `/songs/:id`, or `/playlists/:id` pages:
    * I can click "Edit" to make permanent changes to a song I have posted.

### Deleting Songs

* As a logged in user, I want to be able to delete my song by clicking a Delete button associated with the song anywhere that playlist appears.
  * When I'm on the `/songs`, `/songs/:id`, or `/playlists/:id` pages:
    * I can click "Delete" to permanently delete a song I have posted.

## Playlists

### Upload A Playlist

* As a logged in user, I want to be able to create a playlist.
  * When I'm on the `/new-playlist` page:
    * I can create a new playlist with any songs that were perviously uploaded.

### Viewing/Playing Song Information

* As a logged in _or_ logged out user, I want to be able to view a selection of playlists.
  * When I'm on the `/playlists` page:
    * I can view all posted playlists.

* As a logged in _or_ logged out user, I want to be able to view a specific playlist and its associated songs.
  * When I'm on the `/playlist/:id` page:
    * I can view the content of the playlist, as well as the associated songs and song information
      * As well as being able to play that playlist in the player on everypage in a queue format.

### Updating Songs

* As a logged in user, I want to be able to edit my playlist by clicking an Edit button associated with the playlist anywhere that song appears.
  * When I'm on the `/playlists`, or `/playlist/:id` pages:
    * I can click "Edit" to make permanent changes to a playlist I have posted.

### Deleting Songs

* As a logged in user, I want to be able to delete my song by clicking a Delete button associated with the playlist anywhere that playlist appears.
  * When I'm on the `/playlists`, or `/playlists/:id` pages:
    * I can click "Delete" to permanently delete a playlist I have posted.

## Continuous Play

* As a logged in user, I want to be able to listen to music while browsing the site.
  * When I'm on ANY page in the player I can see:
    * Description:
        1. The title of the song
        2. The artist
        3. The album
    * Controls
        1. Song skip
        2. Song back
        3. Song Pause

            __BONUS__

        4. Like button

## Search
* As a logged in _or_ logged out user, I want to be able to search for and see related content.
  * When I'm using the search bar:
    * I will see either a drop down to select what I want to search for:
        1. Songs
        2. Artists
        3. Albums

        __BONUS__

        4. Users
        5. Playlists
    * Or I will be taken to a page that displays individual sections containing related searches for:
        1. Songs
        2. Artists
        3. Albums

        __BONUS__

        4. Users
        5. Playlists


## Follows/Friends

* As a logged in user, I want to be able to follow other users.
  * When I follow a user:
    * I can see their playlists on my home page
    * I can see songs that they have listened to
    * On my profile page I can see the users I have followed

