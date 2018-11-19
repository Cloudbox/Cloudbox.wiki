Cloudbox Backup and Restore Settings are saved in the file `backup_config.yml`.


##  Location of backup_config.yml ##

```
~/cloudbox/backup_config.yml
```

##  Overview of backup_config.yml ##


```yaml
---
local:
  keep_local_copy: true
  destination: /home/{{user}}/Backups/
rclone:
  enabled: false
  destination: google:/Backups
rsync:
  enabled: false
  dest: rsync://somehost.com/Backups
cron:
  cron_time: weekly
  cron_state: absent
vault_service:
  user:
  pass:
```

## Editing backup_config.yml ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file in nano:

   ```bash
   nano backup_config.yml.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.



##  Options in backup_config.yml

Choose one of the following:

  - [[HTML Page|https://cloudbox.works/wiki/backup_config_yml.html]] (better format) <-- coming soon
  - [[Wiki Page|Options in backup_config.yml]]



