# Add Music from local Folder
1. Create new folder: `mkdir /var/lib/mopidy/media/newfolder`
2. Move your music to this folder
3. Refresh mopidy index: `mopidyctl local scan`
4. Use mpc to create a new Playlist:
   1. `mpc searchadd any newfolder`
   2. `mpc playlist`  gives a list of all tracks on current playlist
   3. `mpc save newfolder` saves the playlist under the name newfolder
   4. `mpc lsplaylists` lists all available playlists. The new one should be listed
# Marry Playlist with RFID Tag
1.  Stop Service for playlist handling `systemctl stop jukebox4kids.playlist.service`
2.  Move to Softwareprojekt `cd /opt/Jukebox4kids`
3.  Start playlist-control manual `python playlist-control.py`
4.  Use new RFID-Tag and copy log-output with RFID uuid and exit programm (CTRL-C)
5.  Edit `nano /opt/Jukebox4kids/playlist.txt` and add copied RFID uuid to newline and add playlist name (uuid=playlist)
4.  Start Service for playlist handling `systemctl start jukebox4kids.playlist.service`


