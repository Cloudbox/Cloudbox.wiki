<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:0 -->

1. [Accessing Sonarr](#1-accessing-sonarr)
2. [General Settings](#2-general-settings)
3. [Media Management](#3-media-management)
4. [Download Clients](#4-download-clients)
	- [NZBGet](#nzbget)
	- [ruTorrent](#rutorrent)
5. [Indexers](#5-indexers)
	- [NZBHydra2](#nzbhydra2)
	- [Jackett](#jackett)
6. [Torrent Cleanup Script](#6-torrent-cleanup-script)
7. [Plex Autoscan](#7-plex-autoscan)
8. [Adding the TV Path](#8-adding-the-tv-path)
9. [Retrieving the API Key](#9-retrieving-the-api-key)

<!-- /TOC -->

---


## 1. Accessing Sonarr

- To access Sonarr, visit https://sonarr._yourdomain.com_


## 2. General Settings

1. Go to "Settings" -> "General".

1. Set "Advanced Settings": `Shown`

### Start-Up

- "Bind Address: `*`

- "Port Number": `8989`

- "URL Base": _blank_

- "Enable SSL": `No` (_SSL is handled by Nginx-Proxy_)

- "Open browser on start": `No`

### Security

- "Authentication": `Forms (Login page)` (_can also be set to `Basic (Browser popup)`_)

- "Username": _your Sonarr username_

- "Password": _your Sonarr password_


### Proxy Settings

- "Use Proxy": `No`

### Logging

- "Log Level": `Debug`


### Analytics

- "Enable": `No` (_your preference_)

### Updates

- "Branch": `develop`

- "Automatic": `Off`

### Save

- Click "Save".



## 3. Media Management

1. Go to "Settings" -> "Media Management".

1. Set "Advanced Settings": `Shown`


### Episode Naming

- "Rename Episodes": `Yes`

- "Replace Illegal Characters": `Yes`

- Set your preferred naming format (you can use the ones mentioned below).

   <details>
   <summary>Plex's Naming Preference</summary> <br />

    Example: <br />
    `/Gotham/Season 01/Gotham - s01e01 - Pilot.mkv`

    Standard Episode Format: <br />
    `{Series Title} - s{season:00}e{episode:00} - {Episode Title}`

    Anime Episode Format: <br />
    `{Series Title} - s{season:00}e{episode:00} - {Episode Title}`

    Daily Episode Format: <br />
    `{Series Title} - {Air-Date} - {Episode Title}`

    Season Folder Format: <br />
    `Season {season:00}`

    Multi-Episode Style: <br />
    `Prefixed Range`

    Reference: https://support.plex.tv/articles/200220687-naming-series-season-based-tv-shows/  <br />
   </details><br />


   <details>
   <summary>Radarr's Wiki Example</summary> <br />

    Example:  <br />
    `The Series Title 2010 - S01E01 - [HDTV-720P PROPER][DTS 5.1][X264]-RLSGRP`

    Standard Episode Format: <br />
    `{Series Title} - S{season:00}E{episode:00} - {[QUALITY FULL]}{[MEDIAINFO AUDIOCODEC}{ MEDIAINFO AUDIOCHANNELS]}{[MEDIAINFO VIDEOCODEC]}{-RELEASE GROUP}`

    Reference: https://github.com/Radarr/Radarr/wiki/Sorting-and-Renaming
   </details><br />




   <details>
   <summary>Desimaniac's Naming Preference</summary> <br />

    Example:  <br />
    `/Gotham/Season 01/Gotham.S01E01.1080p.BluRay.x264-DEMAND.mkv`

    Reference: https://github.com/desimaniac/docs/blob/master/my_sonarr_and_radarr_naming_preferences.md
   </details>


### Folders

- "Create empty series folders": `No`

- "Delete empty folders": `No`


### Importing

- "Skip Free Space Check": `No`

- "Use Hardlinks instead of Copy": `No`

- "Import Extra Files": `Yes` (_can be your preference_)

- "Extra File Extensions": `srt, sub, idx, rar`

### File Management

- "Ignore Deleted Episodes": `No` (_can be your preference_)

- "Download Propers": `Yes` (_can be your preference_)

- "Analyse video files": `No`

- "Change File Date": `None`

- "Recycle Bin": _blank_ (Rclone deletes are sent to Gdrive trash folder, anyway)


### Permissions

- Set Permissions: `No`

### Save

- Click "Save".


## 4. Download Clients

1. Go to "Settings" -> "Download Client".

1. Completed Download Handling

   - Enable: `Yes`

   - Remove: `Yes`

1. Failed Download Handling

   - Redownload: `Yes`

   - Remove: `Yes`



### NZBGet

1. Add a new "NZBGet" download client.

1. Add the following:

   1. Name: NZBGet

   1. Enable: `Yes`

   1. Host: `nzbget`

   1. Port: `6789`

   1. Username:  [[Your NZBGet Username|Install: NZBGet]]

   1. Password:  [[Your NZBGet Password|Install: NZBGet]]

   1. Category: `sonarr`

   1. Use SSL: `No`

   1. Add Paused: `No`

1. Your settings will now look like this:

    ![Sonarr NZBGet Downloader](https://i.imgur.com/rvdkiV8.png)

1. Click "Save" to add NZBGet.


### ruTorrent

1. Add a new "rTorrent" download client.

1. Add the following:

   1. Name: ruTorrent

   1. Enable: `Yes`

   1. Host: `rutorrent`

   1. Port: `80`

   1. URL Path: `RPC2`

   1. Use SSL: `No`

   1. Username: [[Your ruTorrent Username|Install: ruTorrent#login]]

   1. Password: [[Your ruTorrent Password|Install: ruTorrent#login]]

   1. Category: `sonarr`

   1. Directory: _Leave Blank_

1. Your settings will look like this:

   ![Sonarr ruTorrent Downloader](https://i.imgur.com/GBW7jRO.png)

1. Click "Save" to add ruTorrent.



## 5. Indexers

After adding in your favorite [[indexers|Prerequisites: Preferred Downloading Method]], you may add the following ...

### NZBHydra2

1. Click "Settings" -> "Indexers".

2. Click Add Indexer (`+`).

3. Select "Newznab".

4. Add the following:

   1. Name: NZBHydra2

   1. Enable RSS Sync: _Your Preference_

   1. Enable Search: _Your Preference_

   1. URL: `http://nzbhydra2:5076`

   1. API Path: `/api`

   1. API Key: [[Your NZBHydra2 API Key|Install: NZBHydra2#api-key]]

   1. Additional Parameters: _Leave Blank_

5. Your settings will look like this:

    ![Sonarr NZBHydra2](https://i.imgur.com/hZTHgqx.png)

6. Click "Save" to add NZBHydra2.

Note: The "Test" will keep failing until you add an indexer in [[NZBHydra2|Install: NZBHydra2]].

### Jackett

Note: Each Indexer will need to be added separately.

1. Click "Settings" -> "Indexers".

1. Click Add Indexer (`+`)

1. Select "Torznab".

1. Add the following:

   1. Name: Indexer's Name

   1. Enable RSS Sync: _Your Preference_

   1. Enable Search: _Your Preference_

   1. URL: [[Indexer's Torznab Feed|Install: Jackett#3-adding-indexers-to-sonarrradarr]]

   1. API Path: `/api`

   1. API Key: [[Your Jackett API Key|Install: Jackett#3-adding-indexers-to-sonarrradarr]]

   1. Additional Parameters: _Leave Blank_

1. Your settings will look like this:

    ![Sonarr Jackett](https://i.imgur.com/eDAwsaB.png)


1. Click "Save" to add the indexer.



## 6. Torrent Cleanup Script

After Sonarr imports the media files from ruTorrent folder, Torrent Cleanup Script will also delete them from the downloads folder if it was extracted from zip/rar archives by the ruTorrent `unpack` plugin. 

<!--
If the script detects that .rar/.zip files are in the folder that Sonarr just imported from, it will delete the imported video file(s), leaving just the .rar/.zip files for seeding.
-->

1. Click "Settings" -> "Connect".

1. Add a new "Custom Script".

1. Add the following:

   1. Name: Torrent Cleanup

   1. On Grab: `No`

   1. On Download: `Yes`

   1. On Upgrade:  `Yes`

   1. On Rename:`No`

   1. Path: `/scripts/torrent/TorrentCleanup.py`

   1. Arguments:`sonarr`

1. The settings will look like this:

   ![Sonarr Torrent Cleanup Script CloudBox](http://i.imgur.com/nNkMLdB.png)

1. Click "Save" to add the Torrent Cleanup script.


## 7. Plex Autoscan

1. Click "Settings" -> "Connect".

1. Add a new "Webhook".

1. Add the following:

   1. Name: Plex Autoscan

   1. On Grab: `No`

   1. On Download: `Yes`

   1. On Upgrade:  `Yes`

   1. On Rename: `Yes`

   1. Filter Series Tags: _Leave Blank_

   1. URL: [[Your Plex Autoscan URL|Install: Plex-Autoscan#3-obtaining-the-plex-autoscan-url]]

   1. Method:`POST`

   1. Username: _Leave Blank_

   1. Password: _Leave Blank_



1. The settings will look like this:

    ![Sonarr Plex Autoscan](https://i.imgur.com/F8L8R3a.png)


1. Click "Save" to add Plex Autoscan.

## 8. Adding the TV Path

1. When you are ready to add your first show to Sonarr, click the "Path" drop-down and select "Add a different path".

1. Click the blue "Browse" button, select the `tv` folder, scroll to the bottom, and select "OK".

1. Click the green "check" button to add the path.

1. All TV shows added now will have that path set.


## 9. Retrieving the API Key

This is used during the setup of [[Plex Requests|Install: Plex Requests]] and [[Organizr|Install: Organizr]].

* Go to "Settings" -> "General" -> "Security" -> "API Key".
