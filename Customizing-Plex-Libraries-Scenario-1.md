Movie libraries under `/Media/Movies`.

This setup is recommended over Scenario 2 as it is somewhat user-friendly and requires a lot less setup.

_Note: You could do the same to TV shows (i.e. have multiple sub-dirs within `TV`), but this guide will not go over that. However, the steps are similar to the ones below._


Example:

```
Media
├── Movies
│   ├── Movies
│   ├── Movies-4K
│   ├── Movies-Anime
│   ├── Movies-Foreign
│   └── Movies-Kids
├── Music
└── TV
```



<details><summary>Another example of this ... (click to expand) </summary> <br/>
<pre>
 Media
├── Movies
│   ├── 4k
│   ├── All
│   ├── Foreign
│   └── Kids
├── Music
└── TV
</pre>
</details>



## 1. Create Folders in Google Drive


Let's say you wanted to have separate movie libraries for: 
 
- General Movies
- 4K Movies
- Anime
- Foreign Films
- Movies for Kids

You would first have to create these folders within the `/Media/Movies` path in Google Drive. 

However, the root folder of `/Media/Movies` will NOT contain anything but these folders.

_Note: Remember, folders are case sensitive in Google Drive and in Linux (e.g. `4K` and `4k` are 2 different folders)._

For our example, we will create the following folders in Google Drive: 

- `/Media/Movies/Movies`

- `/Media/Movies/Movies-4K`

- `/Media/Movies/Movies-Anime`

- `/Media/Movies/Movies-Foreign`

- `/Media/Movies/Movies-Kids`

Screenshots:

  ![](https://i.imgur.com/kwnNjni.png)

  ![](https://i.imgur.com/VG5zT7y.png)


## 2. Add Libraries to Plex

You will add each of these folders as separate libraries within Plex (see [[example|Install: Plex-Media-Server#adding-the-movie-library]]). You may name these libraries as whatever you want. 

The folders will be located under `/data/Movies` folder within Plex (see [[Paths|Basics: Cloudbox Paths#plex]]).

In our example, this will be: 

- `/data/Movies/Movies`

- `/data/Movies/Movies-4K`

- `/data/Movies/Movies-Anime`

- `/data/Movies/Movies-Foreign`

- `/data/Movies/Movies-Kids`


## 3. Retrieve Plex Library Section IDs

You are going to need to retrieve the section IDs for all these libraries you added (which may or may not be in order). 

To get the Section IDs, go [[here|Plex Library Section IDs]].

For our example, it would look like this:

```
 2018-12-04 05:21:39,590 -     INFO -      PLEX [140360038001904]: Using Plex Scanner
  4: Anime
  5: Foreign Films
  6: Movies for Kids
  1: Movies
  3: Movies 4K
  2: TV Shows
```

_Note: TV Shows has the section ID of 2 because it was added second, after Movies, during initial setup._



## 4. Update Plex Autoscan Config

_Note: For Mediabox / Feederbox setup, the following will be done on the Mediabox._

1. Run the following command:

   ```
   /opt/plex_autoscan/scan.py update_sections
   ```

   _Note: This only updates `Plex_Section_Mappings` part of the config._


1. Restart Plex Autoscan: `sudo systemctl restart plex_autoscan`



## 5. Modify Cloudplow Config

_Note 1: For Mediabox / Feederbox setup, this will be done on the Feederbox._

_Note 2: This is the default setting and may be skipped if you haven't changed it before._

1. On the server's shell, run the following command:

    ```
    nano /opt/cloudplow/config.json
    ```

1. Set the following for `remove_empty_dir_depth`:

   ```json
   "remove_empty_dir_depth": 2,
   ```

1. <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd> to save.

1. Restart Cloudplow: `sudo systemctl restart cloudplow`.


## 6. Change Root Paths in Radarr

Set your Movie Paths in [[Radarr|Install: Radarr#8-adding-the-movies-path]] to reflect the new sub-dirs (e.g. `/movies/3D`).

## 7. Misc


### i. Change Root Paths in Plex Requests

Set the default "Root save directory for movies" on the Radarr setup page of [[Plex Requests|Extras: Plex-Requests#3-settings"Root save directory for movies"]] (e.g. `/movies/3D`).

