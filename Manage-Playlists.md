# Add Music from local Folder
1. Create new folder: `mkdir /var/lib/mopidy/media/newfolder`
2. Move your music to this folder
3. Refresh mopidy index: `mopidyctl local scan`
4. Use mpc to create a new Playlist:
   1. `mpc searchadd any newfolder`
   2. `mpc playlist gives` a list of all tracks on current playlist
   3. `mpc save newfolder` saves the playlist under the name newfolder
   4. `mpc lsplaylists` lists all available playlists. The new one should be listed
# Marry Playlist with RFID Tag

