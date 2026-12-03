<h1 align=center> Off the Charts - Emberlights </h1>

## OUR VISION
> *To unite listeners with the music they enjoy.*

## OUR MISSION
> *We present randomized, genre-based playlists of songs for the user to curate and discover music they love.*

## Core User 
> Explorative listeners who want to find new music they've never heard before.

---
## Project Overview
Off the Charts is an app that helps users find new music by generating a playlist of random songs in a genre and allowing them to curate it into something they'll love.

## Project Description
The app will open to a dashboard that will show the user some key statistics about the songs and albums in the app and their playlists. They will then be able to create a playlist by defining a name, the number of songs, and the genre of the playlist. Created playlists can be navigated to through the library which hosts a list of all playlists that have been created. When viewing a playlist, the user can view songs and remove ones they don't like and they will be repopulated by a new random song.

## Project Goals
- Make something useful: The number one goal of this app is to provide a benefit. Even in the simple format described, a user should still be able to use the app to find new songs to listen to.
- Make something intuitive: The user shouldn't be put on the dashboard and left wondering what to do. The functionality of the app should be easy and intuitive to navigate.

## Core Features & Functionality
| Feature / Functionality | What | When | Why | Where | How |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Search** | Playlists | To find a playlist they would like to view or edit | Over the lifetime of the app, the user will create many playlists and need to be able to find the ones they want. | In a search bar in the your library screen | Keyword search on playlist name |
| **View All** | Playlists | When they need an overview of their created playlists | To look through and find one the user is looking for or to get an overview of what they have | Body of the main dashboard | Displayed on the main dashboard and continuously load more with a `view more` button |
| **Create** | Playlists | When the user desires to create a new playlist of songs | To collect a new genre or curate a new list of songs | Add button on the main dashboard | User enters a genre and playlist size and a playlist of random songs is generated |
| **Edit** | Songs in the playlist | When viewing and curating the playlist | To curate the playlist into songs the user likes | In the playlist view pane | The user clicks a `remove` button on the song they want to swap out |
| **Dashboard / Homepage** | Shows the main overview of playlists and the add button | On entry to the app and when navigating between playlists | To serve as the pane to navigate between playlists and move into creating playlists or searching playlists | Home button in the top left and main landing page (backing out of most pages leads back here) | Simple webpage that pulls playlists from the database each time the load more button is pressed |

## What it looks like!
### Create a Playlist
![Create Playlist Page](site_screenshots/createPlaylist.png)

### View/Edit Playlist
![View/Edit Playlist Page](site_screenshots/View%3AEdit%20Playlist.png)

### Confirm Song Replacement
![Confirm Song Replacement](site_screenshots/Confirm%20Song%20Replacement.png)

## Project Composition
### Presentation
[Here](Presentation.pdf) you can find our presentation of this project covering the business case, userflow/wireframe design, conceptual database model, and our API definitions!

### UI/UX Design
[Here](ui-ux.md) you can find out UI/UX design detailing the userflows and wireframes of the app and how we planned for it to look!

### Database Design Repository
[The Database Design Repository](https://github.com/AMcGohan/cs4900-EmberLights-Database) contains the documentation for the design and implementation of our project's database.

### API Repository
[The API Repository](https://github.com/jigonzalezan/cs4900-Emberlights-API/tree/main) contains the functioning Java Spring API for the app as well as the API Routes documentation and Bruno collection.

### Web Design Repository
[The Web Design Repository](https://github.com/Blake131302/cs4900-EmberLights-WebDev/tree/main) Contains the working front-end for our application built in Angular. 
