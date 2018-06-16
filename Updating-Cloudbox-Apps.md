The info below will show you how to update your Cloudbox apps, individually. 

To update your entire Cloudbox, see [[Updating Cloudbox]].


## Update to a newer version



| Cloudbox Apps                                      | How to update         |
|:-------------------------------------------------- |:--------------------- |
| Plex                                               | Container restart     |
| PlexPy                                             | Update within the app |
| Plex AutoScan                                      | Cloudbox update tag   |
| Sonarr                                             | Container restart     |
| Radarr                                             | Container restart     |
| NZBGet                                             | Container restart     |
| ruTorrent                                          | Cloudbox update tag   |
| Jackett                                            | Container restart     |
| NZBHydra                                           | Container restart     |
| PlexRequests                                       | Update within the app |
| Organizr                                           | Update within the app |
| Portainer                                          | Cloudbox update tag   |
| UnionFS Cleaner <sup name="a1">[\[1\]](#f1) </sup> | Cloudbox update tag   |
| Emby                                               | Cloudbox update tag   |
<br />


**"How to update" options:**

- **"Container restart"**
   
   This means that the Docker container will auto-update the app on container restart. 

   ```
   docker stop <name> && docker start <name>
   ```
   or
   ```
   docker restart <name>
   ```

   _Note: It's recommended to use `docker stop/start <container>` vs `docker restart <container>`, to prevent corrupting data, especially on apps like ruTorrent._

- **"Update within the app"**

   You can simply update within the app itself. Changes will persist after docker restarts. 

- **"Cloudbox update tag"**

   See the next section on how to update Cloudbox apps via the update-tag. 


<br />


## Cloudbox Update Tag


| Apps                        | Ansible Tags                                                |
|:--------------------------- |:--------------------------------------------------------------- |
| Plex                        | `update-plex`         |
| PlexPy                      | `update-plexpy`       |
| Sonarr                      | `update-sonarr`       |
| Radarr                      | `update-radarr`       |
| NZBGet                      | `update-nzbget`       |
| ruTorrent                   | `update-rutorrent`    | 
| Jackett                     | `update-jackett`      |
| NZB Hydra                   | `update-nzbhydra`     |
| Plex Requests - Meteor      | `update-plexrequests` |
| Organizr                    | `update-organizr`     |
| Portainer                   | `update-portainer`    |
| Watchtower                  | `update-watchtower`   |
| Nginx-Proxy and Letsencrypt | `update-nginx`        |




**Instructions:**

1. Go to `~/cloudbox/`

   ```
   cd ~/cloudbox
   ```

2. Run the tag command:

   ```
   sudo ansible-playbook cloudbox.yml --tags TAG
   ```
   Replace `TAG` with the one below. 

   You can also run multiple tags, by placing them next to each other, separated by a comma, without spaces (e.g. --tags TAG1,TAG2).
  
   _Note: If the App is a docker container, running the update tag will rebuild and update the container._ 


---


<sup><b name="f1">[1](#a1)</b></sup> UnionFS Cleaner can also auto-update itself. To enable this, edit `/opt/unionfs_cleaner/config.json` and set `"use_git_autoupdater"` to `true`. 
