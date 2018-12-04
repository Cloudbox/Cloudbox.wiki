<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Intro](#intro)
- [Scenario 1](#scenario-1) (recommended)
- [Scenario 2](#scenario-2)

<!-- /TOC -->

---




# Intro

## Basics

In the default Cloudbox install, there only two main Plex libraries: one for Movies and one for TV Shows. With the idea that all movies are to be placed within the `/Media/Movies` folder in Google Drive.


Default Paths:



   ```
   Media
   ├── Movies
   ├── Music
   └── TV
   ```



If you would like to have custom libraries in Plex, you may do so with this guide. But regardless of what scenario you choose below, the media folders will always be located within the `Media/` folder (`/Media/` on Google Drive and `/mnt/unionfs/Media/` on the server).








## Scenarios

- Adding folders (i.e. libraries) directly under `Media/Movies/` (or `Media/TV/`) (i.e. the standard paths) &rightarrow; [Scenario 1](#scenario-1). This is the recommended option. 

- Adding folders (i.e. libraries) directly under `Media/` &rightarrow; [Scenario 2](#scenario-2). 



## Example 

Here is a simplified version of my library setup, which is based on [Scenario 1](#scenario-1).

 ```
 Media
 ├── Movies
 │   ├── Movies
 │   ├── Movies-4K
 │   ├── Movies-Anime
 │   └── Movies-Kids
 ├── Music
 └── TV
     ├── TV
     └── TV-4K
 ```

- The general location movies in this example is `/Movies/Movies`. But this can be called anything (e.g. `/Movies/Movies-Main/`, `Movies/Movies-All/`).
- `/Movies/Movies-Kids/` folder is for family rated, animated films.
- `/Movies/Movies-Anime/` folder is for Japanese, animated films.
- Kids and Anime libraries are generated via [[Python-PlexLibrary|https://github.com/adamgot/python-plexlibrary]] - a script that builds virtual libraries using symlinks that point to the main Movies library path.







# Scenario 1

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


Let's say you wanted to have separate movie libraries for: 3D, 4K, Foreign, Hollywood, and Kids. You would first have to create these folders within the `/Media/Movies` path in Google Drive. `/Media/Movies` folder will contain nothing but these folders.

_Note: Remember, folders are case sensitive in Google Drive and in Linux (e.g. `4K` and `4k` are 2 different folders)._

In our example, we will create the following folders: `/Media/Movies/3D`, `/Media/Movies/4K`, `/Media/Movies/Foreign`, `/Media/Movies/Hollywood`, and `/Media/Movies/Kids`.

![](https://i.imgur.com/uze7hRK.png)

## 2. Add Libraries to Plex

You will add each of these folders as separate libraries within Plex (see [[example|Install: Plex-Media-Server#adding-the-movie-library]]). You may name these libraries as whatever you want. The folders will be located in the `/data/Movies` folder.

In our example, this will be: `/data/Movies/3D`, `/data/Movies/4K`, `/data/Movies/Foreign`, `/data/Movies/Hollywood`, and `/data/Movies/Kids`.

## 3. Retrieve Plex Library Section IDs

 - See [[Plex Library Section IDs]].


## 4. Modify Plex Autoscan Config

_Note: For Mediabox / Feederbox setup, this will be done on the Mediabox._

1. On the server's shell, run the following command:

    ```
    nano /opt/plex_autoscan/config/config.json
    ```

1. Scroll down to the `PLEX_SECTION_PATH_MAPPINGS` section.

    1. Under this section, you will need to add your section IDs and the library paths (as located within the `/Media` folder in Google Drive).

       The format will look like:

       ```json
       "SECTION_NUMBER": [
           "/Movies/<folderpath>/"
       ],
       ```

       Note 1: Make sure the folder paths are within quotes (e.g. `"/Movies/3D"`) and there is a comma (`,`) after the close bracket (`]`) - all except the last one (see example below).

       Note 2: Since folders are case sensitive, make sure the folder path matches the same case as the folders you created in Google Drive (e.g. `"/Movies/4K"` is not the same as `"/Movies/4k"`).

    1. After the changes, the section will now look similar to this:

       ```json
       "PLEX_SECTION_PATH_MAPPINGS": {
          "1": [
              "/Movies/3D/"
          ],
          "2": [
              "/Movies/4K/"
          ],
          "3": [
              "/Movies/Foreign/"
          ],
          "4": [
              "/Movies/Hollywood/"
          ],
          "5": [
              "/Movies/Kids/"
          ],
          "6": [
              "/TV/"
          ],
          "7": [
              "/Music/"
          ]
       },
       ```

1. <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd> to save.


1. Restart Plex Autoscan: `sudo systemctl restart plex_autoscan`


_Note: Do not modify `SERVER_PATH_MAPPINGS` as this does not require any changes._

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

***

# Scenario 2

Movie libraries under `/Media`.

This setup is not recommended as there are more chances of making mistakes and it not working as desired. It also requires a lot more customizing and changing of Sonarr/Radarr root paths. 

Example:

```
Media
├── Movies-3D
├── Movies-4K
├── Movies-Foreign
├── Movies-Hollywood
├── Movies-Kids
├── Music
└── TV

```




_Note: You could do the same to TV shows, but this guide will not go over that. However, the steps are similar to the ones below._



## 1. Create Folders in Google Drive


Let's say you wanted to have separate movies libraries for: general movies folder, 3D, 4K, Foreign, Hollywood, and Kids. You would first have to create these folders within the `/Media` path in Google Drive. `/Media/` folder will contain nothing but these folders (and the `TV` folder).

_Note: Remember, folders are case sensitive in Google Drive and in Linux (e.g. `4K` and `4k` are 2 different folders)._

In our example, we will create the following folders: `/Media/Movies-3D`, `/Media/Movies-4K`, `/Media/Movies-Foreign`, `/Media/Movies-Hollywood`, and `/Media/Movies-Kids`.


![](https://i.imgur.com/iuRepcO.png)

## 2. Add Libraries to Plex

You will add each of these folders as separate libraries within Plex (see [[example|Install: Plex-Media-Server#adding-the-movie-library]]). You may name these libraries as whatever you want. The folders will be located in the `/data` folder.

In our example, this will be: `/data/Movies-3D`, `/data/Movies-4K`, `/data/Movies-Foreign`, `/data/Movies-Hollywood`, and `/data/Movies-Kids`.


## 3. Retrieve Plex Library Section IDs

 - See [[Plex Library Section IDs]].


## 4. Modify Plex Autoscan Config

_Note: For Mediabox / Feederbox, this will be done on the Mediabox._

1. On the server's shell, run the following command:

    ```
    nano /opt/plex_autoscan/config/config.json
    ```

1. Scroll down to the `PLEX_SECTION_PATH_MAPPINGS` section.

   1. Under this section, you will need to add your section IDs and the library paths (as located within the `/Media` folder in Google Drive).


       The format will look like:

       ```json
       "SECTION_NUMBER": [
           "/<folder>/"
       ],
       ```

       Note 1: Make sure the folder paths are within quotes (e.g. `"/Movies-3D"`) and there is a comma (`,`) after the close bracket (`]`) - all except the last one (see example below).

       Note 2: Since folders are case sensitive, make sure the folder path matches the same case as the folders you created in Google Drive (e.g. `"/Movies-4K"` is not the same as `"/Movies-4k"`).

   1. After the changes, the section will now look similar to this:

       ```json
       "PLEX_SECTION_PATH_MAPPINGS": {
          "1": [
              "/Movies-3D/"
          ],
          "2": [
              "/Movies-4K/"
          ],
          "3": [
              "/Movies-Foreign/"
          ],
          "4": [
              "/Movies-Hollywood/"
          ],
          "5": [
              "/Movies-Kids/"
          ],
          "6": [
              "/TV/"
          ],
          "7": [
              "/Music/"
          ]
       },
       ```


1. Scroll down to the `SERVER_PATH_MAPPINGS` section.

    1. Under this section, you will need to add library paths (as seen from within Plex) with the corresponding `/mnt/unionfs/Media/` path.

        The format will look like:

        ```json
        "/data/<folder>": [
          "/mnt/unionfs/Media/<folder>"
        ],
        ```

       Note: Make sure the folder paths are within quotes (e.g. `"/data/Movies-3D/"`) and there is a comma (`,`) after the close bracket (`]`) - all except the last one (see example below).

    1. After the changes, the section will now look similar to this:

        ```json
        "SERVER_PATH_MAPPINGS": {
          "/data/Movies-3D/": [
            "/mnt/unionfs/Media/Movies-3D/",
            "My Drive/Media/Movies-3D/"
          ],
          "/data/Movies-4K/": [
            "/mnt/unionfs/Media/Movies-4K/",
            "My Drive/Media/Movies-4K/"
          ],
          "/data/Movies-Foreign/": [
            "/mnt/unionfs/Media/Movies-Foreign/",
            "My Drive/Media/Movies-Foreign/"
          ],
          "/data/Movies-Hollywood/": [
            "/mnt/unionfs/Media/Movies-Hollywood/",
            "My Drive/Media/Movies-Hollywood/"
          ],
          "/data/Movies-Kids/": [
            "/mnt/unionfs/Media/Movies-Kids/",
            "My Drive/Media/Movies-Kids/"
          ],
          "/data/TV/": [
            "/tv/",
            "/mnt/unionfs/Media/TV/"
            "My Drive/Media/TV/"
          ],
          "/data/Music/": [
            "/music/",
            "/mnt/unionfs/Media/Music/",
            "My Drive/Media/Music/"
          ]
        },
        ```

        Note: There may be paths such as `"My Drive/Media/Movies/"` filled in for [[Google Drive monitoring|Plex Autoscan Extras#google-drive-monitoring]]. if you are not planning on using this feature of Plex Autoscan, you can simply ignore them. However, if you do want to use it, then you will need to tweak the folers to match your Google Drive folder paths. See [[Plex Autoscan Extras|Plex Autoscan Extras#google-drive-monitoring]] for more info. 

1. <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd> to save.

1. Restart Plex Autoscan: `sudo systemctl restart plex_autoscan`


## 5. Modify Cloudplow Config

_Note: For Mediabox / Feederbox, this will be done on the Feederbox._

1. On the server's shell, run the following command:

    ```
    nano /opt/cloudplow/config.json
    ```

1. Set the following for `remove_empty_dir_depth`:

   ```json
   "remove_empty_dir_depth": 1,
   ```

1. <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd> to save.

1. Restart Cloudplow: `sudo systemctl restart cloudplow`.


## 6. Change Root Paths in Radarr

Set your Movie Paths in [[Radarr|Install: Radarr#8-adding-the-movies-path]] to reflect the new sub-dirs (e.g. `/mnt/unionfs/Media/Movies-3D`).


## 7. Misc


### i. Change Root Paths in Plex Requests

Set the default "Root save directory for movies" on the Radarr setup page of [[Plex Requests|Extras: Plex-Requests#3-settings"Root save directory for movies"]] (e.g. `/mnt/unionfs/Media/Movies-3D`).
