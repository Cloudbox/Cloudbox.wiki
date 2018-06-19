<!-- TOC depthFrom:1 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Intro](#intro)
- [Config](#config)
- [CLI](#cli)


<!-- /TOC -->


## Intro

**[Cloudplow](https://github.com/l3uddz/cloudplow)** (**CP**) is a script by [l3uddz](https://github.com/l3uddz) that has three main components. 

  - Uploader to Rclone remote: Files are moved off local storage. With support for multiple uploaders (i.e. remote/folder pairings).

  - UnionFS Cleaner functionality: Deletion of UnionFS-Fuse whiteout files (`*_HIDDEN~`) and their corresponding "whited-out" files on Rclone remotes. With support for multiple remotes (useful if you have multiple Rclone remotes mounted).

  - Automatic remote syncer: Sync between two different Rclone remotes using 3rd party VM instances. With support for multiple remote/folder pairings. With support for multiple syncers (i.e. remote/remote pairings).


### Remote Uploader Function

As setup for Cloudbox, **Cloudplow** uploads all the content in `/mnt/local/Media/` (see [[Paths|Basics: Cloudbox Paths#clouplow]]) to your cloud storage provider (e.g. Google Drive), after the folder reaches a `200` GB size threshold, when checked every `30` minutes.

_Note: size threshold and interval can be changed via steps mentioned on this page._


<details>
<summary>Google Drive Ban Sleep</summary><br />

Recently, Google Drive has implemented a max upload of ~750GB per day. When this limit is reached, Google Drive will put you in a 24 hour soft ban. When **Cloudplow** encounters this (as "Failed to copy: googleapi: Error 403: User rate limit exceeded"), it will go into a 25 hour ban sleep, and upon waking up, will resume checking and uploading tasks. This is so much better than having a Rclone task running all day long with the bwlimit set at 8M. 

_Note: The keywords or phrases that are monitored during Rclone tasks (that will cause this remote's upload task to abort), and the sleep time that those Rclone tasks are suspended for, can be changed at any time by editing the `config.json` file._

</details>



### UnionFS Cleaner Function

On top of uploading your media files to the cloud storage, **Cloudplow** also functions as a UnionFS whiteout cleaner (i.e. `*_HIDDEN~` files).

<details>
<summary>What are hidden files?</summary><br />

When Sonarr & Radarr upgrade your media files, they attempt delete the previous ones. When that data is still on the local server, it is deleted immediately, but when it has been moved to the cloud storage provider, for example Google Drive, it is unable to do so because the Google Drive mount is set as read-only (via Plexdrive). 

Instead, UnionFS will create a whiteout file (a blank file in the format of `filename.ext_HIDDEN~`) that makes the file invisible to whatever tries to access it via the UnionFS mount (.e.g. `/mnt/unionfs/`) and, therefore, Sonarr & Radarr will consider the file deleted, however, the media file will still exist on the cloud. 

To resolve this, on the next upload task (i.e. when size threshold is reached on the next interval check), **Cloudplow** will scan for the whiteout file(s), remove the corresponding media file from the cloud storage, then remove the whiteout file (since it isn't needed anymore), and as a result, keep your content free of duplicates. 
</details>







## Config

### Location

```
/opt/cloudplow/config.json
```

### Default config.json file

See [[Config: Cloudplow]]




### Modify Upload Threshold and Interval

```json
    "uploader": {
        "google": {
            "check_interval": 30,
            "exclude_open_files": true,
            "max_size_gb": 200,
            "opened_excludes": [
                "/downloads/"
            ],
            "size_excludes": [
                "downloads/*"
            ]
        }
```


- `"check_interval":` how often (in minutes) **Cloudplow** should checks the size of `/mnt/local/Media`.

- `"max_size_gb":` max size (in GB) **Cloudplow** will allow `/mnt/local/Media` to get before initiating an upload/move to the cloud (e.g. Google Drive). 

  _Note: Must not be less than 2 GB._

- Restart **Cloudplow** after any changes to config.json: `sudo systemctl restart cloudplow`



### Plex Integration (Dev branch currently)

Throttle **Cloudplow** uploads during active Plex streams.

```json
  "plex": {
      "enabled": false,
      "url": "https://plex.domain.com",
      "token": "",
      "poll_interval": 60,
      "max_streams_before_throttle": 1,
      "rclone": {
          "url": "http://localhost:7949",
          "throttle_speed": "25M"
      }
  }
```
- `plex`

  - `enabled` - Set to `true` to enable.

  - `url` - Fill in your Plex URL.

  - `token` - Fill in your [[Plex Access Token]].

  - `poll_interval` - How often to check (in seconds).

  - `max_streams_before_throttle` - How many streams are allowed before enabling throttling. 

  - `rclone`
 
    - `url` - Leave as default. 

    - `throttle_speed` - What speed to throttle uploads to. Where `M` is MB/s. 


### Enable Pushover Notifications


Notifications will be sent when **Cloudplow**...
- starts an upload task.
- is put into a ban sleep.
- is restored after a ban sleep.
- completes an upload task.

To enable Pushover notifications, click [[here|Pushover#cloudplow]].


<img src="https://i.imgur.com/LeIt8BC.png">



## CLI


You can run a manual **Cloudplow** task from anywhere, just by using the `cloudplow` command. 

### Manual Clean

To immediately clean the hidden files and remove deleted files from the cloud:

```
cloudplow clean
```

### Manual Upload

To start uploading right away, regardless of what the folder size is: 

```
cloudplow upload
```