
## Plex Autoscan


### Check Status:
```
sudo systemctl status plex_autoscan.service
```

### Previous Activity:

```
cat /opt/unionfs_cleaner/activity.log
```

Older logs are named as plex_autoscan.log.1, plex_autoscan.log.2, etc.

### Live Log:
```
tail -f /opt/plex_autoscan/plex_autoscan.log
```
or
```
sudo journalctl -fu plex_autoscan.service
```

## UnionFS Cleaner


### Check Status:
```
sudo systemctl status unionfs_cleaner.service
```

### Previous Activity:

```
cat /opt/unionfs_cleaner/activity.log
```

Older logs are named as activity.log.1, activity.log.2, etc.

### Live Log:
```
tail -f /opt/unionfs_cleaner/activity.log
```
or
```
sudo journalctl -fu unionfs_cleaner.service
```

## Plexdrive

### Check Status:
```
sudo systemctl status plexdrive.service
```


### See a live log:
```
sudo journalctl -fu plexdrive.service
```

## UnionFS

### Check Status:
```
sudo systemctl status unionfs.service
```

### See a live log:
```
sudo journalctl -fu unionfs.service
```

## Backups

Logs are stored in `~/logs`. 

### Previous Backups:

```
cat ~/logs/cloudbox_backup-2018-05-17_00-00-01.log
```

### Current Backup:

```
tail -f ~/logs/cloudbox_backup-2018-05-18_00-00-01.log
```



## Docker Logs

Find the container name: `docker ps -a`

### Live logs

#### Live log (from the beginning of the log):
```
docker logs -follow <container_name>
```

#### Live log (from the last 10 lines of the log):
```
docker logs --follow --tail 10 <container_name>
```


#### Examples:

```
docker logs -f letsencrypt
```

Note: `--follow` = `-f`



