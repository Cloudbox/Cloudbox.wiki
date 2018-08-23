
##  Overview of settings.yml ##


```yaml
---
downloads:
  nzbs: /mnt/local/downloads/nzbs
  torrents: /mnt/local/downloads/torrents
nzbget:
  downloads:
rutorrent:
  downloads:
plex:
  tag: public
  transcodes: /home/{{user}}/transcodes
rclone:
  version: latest
backup:
  tar_dest: /home/{{user}}/Backups
  rsync_dest: rsync://somehost.com/Backups
  rclone_dest: google:/Backups
  keep_local_copy: true
  use_rsync: false
  use_rclone: false
  cron_time: weekly
  cron_state: absent
  pushover_app_token:
  pushover_user_key:
```

##  Options in settings.yml

Choose one of the following:

  - [[HTML Page|https://cloudbox.rocks/wiki/settings_yml.html]] (better format)
  - [[Wiki Page|Options in settings.yml]]


## Deprecated Options in settings.yml

The following options are deprecated and will be removed in the future.

```yaml
nzbget:
  downloads:
rutorrent:
  downloads:
```

```yaml
backup:
  .
  .
  .
  pushover_app_token:
  pushover_user_key:
```

New users are asked to ignore them.

## Editing settings.yml ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file in nano:

   ```bash
   nano settings.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.

