This page will show you how setup Cloudbox so that it downloads into UnionFS and allows for instant moves between downloads and media folders. 

**Warning**: Downloading within UnionFS can cause a high disk IO, so much so that it could lead to slow loading of Sonarr/Radarr and Error 502s. 


## NZBGet

1. Go to "Settings" -> "Paths" -> "MainDir".

2. Change path to:

   ```
   /mnt/unionfs/downloads/nzbget
   ```

   _Note: This assumes your NZBGet downloads folder was set to `/mnt/local/downloads/nzbget/` during the initial [[setup|First Time Install: Configuring Settings]]. If it is located elsewhere (e.g. `~/downloads/nzbget/`), then you will need to move the downloads folder to `/mnt/local/downloads/nzbget/` beforehand._ 


## ruTorrent

**Warning**: Even though this section covers ruTorrent, it is advised that you don't do this, as the heavy load of torrents reading/writing to UnionFS could cause the mount point to crash, and leading to torrent downloading/seeding failures. 

**Note**: Files that are still being seeded by ruTorrent will be ignored during UFSC/CP upload tasks.

1. Open `/opt/rutorrent/rtorrent/rtorrent.rc`.

2. Change `directory` to:

   ```
   directory = /mnt/unionfs/downloads/rutorrent
   ```

   _**Note**: This assumes your ruTorrent downloads folder was set to`/mnt/local/downloads/rutorrent/` during the initial [[setup|First Time Install: Configuring Settings]]. If it is located elsewhere (e.g. `~/downloads/rutorrent/`), then you will need to move the downloads folder to `/mnt/local/downloads/rutorrent/` beforehand._ 

## Sonarr

### Settings

1. Go to "Settings" -> "General".

1. Set "Advanced Settings": `Shown`.

1. Scroll down to "Importing".

1. Set "Use Hardlinks instead of Copy" to `No`.

   **Note**: Having this option enabled will prevent actively seeded/open files from being uploaded during UFSC/CP upload tasks.


### Series

1. Go to "Series" -> "Series Editor" -> Select your TV Shows -> "Root Folder" -> "Add a different path".

1. On the popup window:

   1. Enter in:

   ```
   /mnt/unionfs/Media/TV/
   ```

   _**Note**: If you are using Customized paths, then select the proper TV shows path within `/mnt/unionfs/Media/`._

   1. Press the green check mark to close the window.

1.  Click the blue "Save" button.


## Radarr

### Settings

1. Go to "Settings" -> "General".

1. Set "Advanced Settings": `Shown`.

1. Scroll down to "Importing".

1. Set "Use Hardlinks instead of Copy" to `No`.

   **Note**: Having this option enabled will prevent actively seeded/open files from being uploaded during UFSC/CP upload tasks.



### Movies

1. Go to "Movies" -> "Movies Editor" -> Select your movies -> "Root Folder" -> "Add a different path".

1. On the popup window:

   1. Enter in:

      ```
      /mnt/unionfs/Media/Movies/
      ```

      _**Note**: If you are using Customized paths, then select the proper movies path within `/mnt/unionfs/Media/`._

   1. Press the green check mark to close the window.

1.  Click the blue "Save" button. 


## Plex Autoscan

No changes required.


## Plex

No changes required. 
