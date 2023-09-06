# User Stories

## Songs

1. As a user, I want to be able to view a list of all songs on the platform, so that I can explore and discover new music.
   - When I'm on the platform's home page:
     - I should see a curated list of songs from various artists and genres.
     - I can click on a song to view its details and listen to a preview.

2. As a user, I want to create a new song, providing its title, artist, and other relevant information, so that I can share my music with others.
   - When I'm logged in and on the song creation page `/songs/create`:
     - I should see a form where I can enter the song's title, artist, genre, and upload the audio file.
     - After submission, the song should be added to the platform's song database.

3. As a user, I want to update the information of a song I've created, in case there are any changes or corrections needed.
   - When I'm logged in and on the song details page of a song I've created `/songs/:songId`:
     - I should see an "Edit" button that allows me to update the song's title, artist, genre, and audio file.
     - After editing, the song's information should be updated in the database.

4. As a user, I want to be able to delete a song I've created, in case I no longer want it to be available on the platform.
   - When I'm logged in and on the song details page of a song I've created `/songs/:songId`:
     - I should see a "Delete" button that allows me to permanently remove the song from the platform.

## Artist Page

5. As a user, I want to view a list of all artists on the platform, so that I can learn more about them and their music.
   - When I'm on the platform's artists page `/artists`:
     - I should see a list of all the artists with their names and profile pictures.
     - Clicking on an artist should take me to their artist page.

6. As a user, I want to create an artist page, where I can provide information about myself as an artist and showcase my work.
   - When I'm logged in and on the artist creation page `/artists/create`:
     - I should see a form where I can enter my artist name, bio, profile picture, and links to my social media profiles.
     - After submission, my artist page should be created and visible to others.

7. As a user, I want to update the information on my artist page, such as bio and profile picture, to keep it current.
   - When I'm logged in and on my artist page `/artists/:artistId`:
     - I should see an "Edit" button that allows me to update my artist name, bio, profile picture, and social media links.
     - After editing, the changes should be reflected on my artist page.

8. As a user, I want the ability to delete my artist page if I no longer want to be featured on the platform.
   - When I'm logged in and on my artist page `/artists/:artistId`:
     - I should see a "Delete" button that allows me to permanently remove my artist page from the platform.

## Playlist

9. As a user, I want to view a list of all the playlists I've created, as well as playlists created by other users, to discover new music.
   - When I'm logged in and on the playlists page `/playlists`:
     - I should see a list of all the playlists, including my own and those created by others.
     - Clicking on a playlist should take me to its details.

10. As a user, I want to add songs to my playlists, allowing me to create customized playlists with my favorite tracks.
    - When I'm on a playlist's detail page `/playlists/:playlistId`:
      - I should see an "Add Song" button that allows me to search for and add songs from the platform's database to the playlist. (Bonus for full implentation of search funcionality)
    - While browsing other artist's songs or any song page, I should be able to add it to one of my playlist, if no playlists are created, it will instead prompt to create a new playlist and then add that song to it.

11. As a user, I want to remove songs from my playlists or delete entire playlists if I no longer want them.
    - When I'm on a playlist's detail page `/playlists/:playlistId`:
      - I should see options to remove individual songs from the playlist or delete the entire playlist.

12. As a user, I want the option to delete a playlist I've created, in case I no longer need it.
    - When I'm on a playlist's detail page `/playlists/:playlistId`:
      - I should see a "Delete" button that allows me to permanently remove the playlist.

## Likes

13. As a user, I want to see a list of all the songs I've liked, making it easy to access my favorite tracks.
    - When I'm logged in and on any page:
      - I should see a drop down when I click on my profile icon, which will have a button that will take me to `/likedSongs/:userId` which will show me all the songs that I have liked

14. As a user, I want to add songs to my liked songs list, so I can quickly find and listen to them later.
    - When I'm on a song's detail page `/songs/:songId`:
      - I should see a "Like" button that allows me to add the song to my liked songs list.

## Additional Bonus Feature (Audio Visualizer)

15. As a user, I want to see an audio visualizer on the song detail page, using react-player, to enhance my music listening experience.
    - When I'm on a song's detail page `/songs/:songId`:
      - I should see an audio visualizer that reacts to the music being played, enhancing the overall listening experience.

16. As a user, I want to be able to search through the website to be able to find certain songs that I want
    - When I'm on the search page `/search` I should see a search bar where I'm able to find any song I want that is on the site
