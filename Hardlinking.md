WIP

This guide will setup Cloudbox so that it downloads into UnionFS and allows for instant moves between download and media folders. 

**Warning**: Downloading within UnionFS can cause a high disk IO, so much so that it could lead to slow loading of Sonarr/Radarr and Error 502s. 


**Warning**: Even though this guide covers ruTorrent, it is advised that you dont do this, as the heavy load of torrents reading/writing to UnionFS can cause the mount point to crash.


