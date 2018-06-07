# Intro
For setups with separate Feeder and Plex boxes, you will have newly downloaded media that will not be instantly available on cloud storage (e.g. Google Drive) and, therefore, inaccessible to Plex when Sonarr/Radarr sends a media scan request. 

To remedy this issue, you can use Cloudbox's Feeder Mounter to mount your Feederbox's `/mnt/local` path, onto your Plexbox's `/mnt/feeder`, so that you are able to play those newly downloaded media files even if they haven't been uploaded to the cloud. 

# Setup
The following steps will be done on the Plexbox.

1. In rclone config, create an sftp remote, called `feeder`, to your Feederbox.

   [![asciicast](https://asciinema.org/a/184084.png)](https://asciinema.org/a/184084)

2. In your Cloudbox folder, run the following command: 

   ```
   sudo ansible-playbook cloudbox.yml --tags mount-feederbox
   ```
3. Your docker containers will restart and media on Feederbox will be available in Plex (and Emby). 


## Undo Setup

1. Disable `feeder.service`.

   ```
   sudo systemctl stop feeder.service
   sudo systemctl disable feeder.service
   ```

1. Edit `/etc/systemd/system/unionfs.service` and change this line:

   ```
   ExecStart=/usr/bin/unionfs-fuse -o cow,allow_other,nonempty /mnt/feeder=RW:/mnt/plexdrive=RO /mnt/unionfs
   ```

   to

 
   ```
   ExecStart=/usr/bin/unionfs-fuse -o cow,allow_other,nonempty /mnt/local=RW:/mnt/plexdrive=RO /mnt/unionfs
   ```
 
1. Reload Daemon and Restart Unionfs

   ```
   sudo systemctl daemon-reload
   sudo systemctl restart unionfs.service
   ```