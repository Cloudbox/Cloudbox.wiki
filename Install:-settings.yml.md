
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

- [[HTML Page|https://cloudbox.rocks/wiki/settings.html]] (better format)
- [[Wiki Page|Cloudbox Settings Options]]

Note: The following options will be depecrated in the future, new users are asked to ignore them.

New users will skip the following options:

```yaml
---
nzbget:
  downloads:
rutorrent:
  downloads:
```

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

