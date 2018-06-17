## What is UnionFS Cleaner?

**[Cloudplow](https://github.com/l3uddz/cloudplow)** (**CP**) is a script by [l3uddz](https://github.com/l3uddz) that has three main components. 

  - Uploader to Rclone remote: Files are moved off local storage. With support for multiple uploaders (i.e. remote/folder pairings).

  - UnionFS Cleaner functionality: Deletion of UnionFS-Fuse whiteout files (*_HIDDEN~) and their corresponding "whited-out" files on Rclone remotes. With support for multiple remotes (useful if you have multiple Rclone remotes mounted).

  - Automatic remote syncer: Sync between two different Rclone remotes using 3rd party VM instances. With support for multiple remote/folder pairings. With support for multiple syncers (i.e. remote/remote pairings).
 
_To learn more about Cloudplow and all the options available, visit [https://github.com/l3uddz/cloudplow](https://github.com/l3uddz/cloudplow)._


### Remote Uploader Function

As setup for Cloudbox, **CP** uploads all the content in `/mnt/local/Media/` (see [[Paths|Basics: Cloudbox Paths#clouplow]]) to your cloud storage provider (e.g. Google Drive), after the folder reaches a `200GB` size threshold, when checked every `30` minutes.

_Note: size threshold and interval can be changed via steps mentioned on this page._


<details>
<summary>Google Drive Ban Sleep</summary><br />

Recently, Google Drive has implemented a max upload of ~750GB per day. When this limit is reached, Google Drive will put you in a 24 hour soft ban. When **CP** encounters this (as "Failed to copy: googleapi: Error 403: User rate limit exceeded"), it will go into a 25 hour ban sleep, and upon waking up, will resume checking and uploading tasks. This is so much better than having a Rclone task running all day long with the bwlimit set at 8M. 

_Note: The keywords or phrases that are monitored during Rclone tasks (that will cause this remote's upload task to abort), and the sleep time that those Rclone tasks are suspended for, can be changed at any time by editing the `config.json` file._

</details>



### UnionFS Cleaner Function

On top of uploading your media files to the cloud storage, **CP** functions as a UnionFS whiteout cleaner (i.e. `*_HIDDEN~` files)  

<details>
<summary>What are hidden files?</summary><br />

When Sonarr & Radarr upgrade your media files, they attempt delete the previous ones. When that data is still on the local server, it is deleted immediately, but when it has been moved to Google Drive, it is unable to do so because the Google Drive mount is set as read-only (via Plexdrive). Instead, UnionFS will create a whiteout file (a blank file in the format of `filename.ext_HIDDEN~`) that makes the file invisible to whatever tries to access it via the UnionFS mount (.e.g. `/mnt/unionfs/`) and, therefore, Sonarr & Radarr will consider the file deleted, however, the media file will still exist on the cloud. 

To resolve this, on the next upload task (i.e. when size threshold is reached on the next interval check), **CP** will scan for the whiteout file(s), remove the corresponding media file from the cloud storage, then remove the whiteout file (since it isn't needed anymore), and as a result, keep your content free of duplicates. 
</details>







## Cloudplow Config




### Default config.json file

```json

{
    "cloud_folder": "/mnt/plexdrive",
    "dry_run": false,
    "du_excludes": ["*.partial~"],
    "local_folder": "/mnt/local/Media",
    "local_folder_check_interval": 30,
    "local_folder_size": 200,
    "local_remote": "google:/Media",
    "lsof_excludes": [
        ".partial~"
    ],
    "pushover_app_token": "",
    "pushover_user_token": "",
    "rclone_bwlimit": "",
    "rclone_checkers": 16,
    "rclone_chunk_size": "8M",
    "rclone_excludes": [
        "**partial~",
        "**_HIDDEN",
        ".unionfs/**",
        ".unionfs-fuse/**"
    ],
    "rclone_remove_empty_on_upload": {
        "/mnt/local/Media/Movies": 1,
        "/mnt/local/Media/TV": 1
    },
    "rclone_transfers": 8,
    "remote_folder": "google:",
    "unionfs_folder": "/mnt/local/.unionfs-fuse",
    "use_config_manager": true,
    "use_git_autoupdater": true,
    "use_upload_manager": true
}
```




### Modify Upload Threshold and Interval


1. On the server's shell, run the following command:

    ```
    nano /opt/unionfs_cleaner/config.json
    ```

1. Set `"local_folder_check_interval":` to specify the interval (in min) UnionFS Cleaner checks the size of local_folder (i.e. /mnt/local/Media).

   - Note: Make sure there is a comma (`,`) at the end.

1. Set `"local_folder_size":` to specify the max size, in GB (but not less than 2GB), UnionFS Cleaner will allow the local_folder (i.e. /mnt/local/Media) to get before initiating an upload/move to Google Drive. 

   - Note: Make sure there is a comma (`,`) at the end.

1. `Ctrl-x`, `y`, and `enter` to save.

1. UnionFS Cleaner will restart itself when it detects config.json has changed.


### Enable Pushover Notifications


Notifications will be sent when UnionFS Cleaner..
- begins an upload task.
- skips an upload task due to files being accessed.
- is put into a 25 hour ban sleep.
- is restored after the ban sleep.

To enable Pushover notifications, click [[here|Pushover#unionfs-cleaner]].


<img src="https://i.imgur.com/hiriDUc.png">


