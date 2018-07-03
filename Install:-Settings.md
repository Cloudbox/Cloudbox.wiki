## Editing Settings ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Create a settings from from the default one:

   ```bash
   cp settings.yml.default settings.yml
   ```
   _Note: Only do this if a settings.yml doesn't exist._

1. Open the file in nano:

   ```bash
   nano settings.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl+X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.


##  Overview of Settings ##


```yaml
---
user: seed
passwd: password123
domain: testcloudbox.ml
email: your@email.com
cloudflare_api_token:
nzbget:
  downloads: /mnt/local/downloads/nzbget
rutorrent:
  downloads: /mnt/local/downloads/rutorrent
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

##  Options in Settings

To see the information below in a nice-looking table, click [[here|https://pste.eu/p/4Ycx.html]]. (not working right now)


- [[Wiki Page|Cloudbox Settings Options]] 

---
