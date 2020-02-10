Cloudbox Backup and Restore Settings are saved in the file `~/cloudbox/backup_config.yml`.


##  Location of backup_config.yml ##

```
~/cloudbox/backup_config.yml
```

##  Overview of backup_config.yml ##


```yaml
---
local:
  enable: yes
  destination: /mnt/local/Backups/Cloudbox
rclone:
  enable: yes
  destination: google:/Backups/Cloudbox
rsync:
  enable: no
  dest: rsync://somehost.com/Backups/Cloudbox
cron:
  cron_time: weekly
  cron_state: absent
restore_service:
  user:
  pass:
misc:
  snapshot: true
```

## Editing backup_config.yml ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file in nano:

   ```bash
   nano backup_config.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.



##  Options in backup_config.yml

Choose one of the following:

  - [[HTML Page|https://htmlpreview.github.io/?https://cloudbox.works/wiki/backup_config_yml.html]] (better format) <-- coming soon
  - [[Wiki Page|Options in backup_config.yml]]



