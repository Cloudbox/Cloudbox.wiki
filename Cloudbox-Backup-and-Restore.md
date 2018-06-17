<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Intro](#intro)
- [Cloudbox Backup](#cloudbox-backup)
	- [Manual Backup](#manual-backup)
	- [Scheduled Backup](#scheduled-backup)
- [Cloudbox Restore](#cloudbox-restore)


<!-- /TOC -->

---



# Intro

Backup and Restore is an integral part of Cloudbox, this is what makes it so great! Everything related to installed applications can be backed up. 

_Note 1: Torrent seeding content, anything in `/mnt/`, `/home/`, or anywhere else other than the `/opt/` folder, will **NOT** be backed up (media files are moved to Google Drive via [[UnionFS Cleaner]], anyway)._


_Note 2: If you wish to move your Cloudbox to another server, see [[Migrating Cloudbox]]._

<br />


| Items Backed UP           | Backed Up From            | Restored To              |
|:------------------------- |:------------------------- |:------------------------ |
| Apps                      | `/opt/<apps>/`             | `/opt/<apps>/`          |
| Cloudbox settings         | `~/cloudbox/settings.yml` |                          |
| Rclone config             | `~/.config/rclone/rclone.conf`  | `~/.config/rclone/rclone.conf`| 


# Cloudbox Backup

**Cloudbox Backup** creates a backup .tar file of the entire `/opt` folder, which includes all settings and configuration files for the Docker apps installed with Cloudbox, and uploads it to your Google Drive or Rsync remote. Backup can be ran manually for an immediate backup or scheduled to run periodically.


## Manual Backup

This is handy for times when you just need to make an immediate backup of your server, regardless of whether you have backup scheduler enabled or not. 

1. Go into your Cloudbox folder 
 
   ```shell
   cd ~/cloudbox 
   ```

2. Set the following in your [[settings.yml|First Time Install: Configuring Settings]] file:

   - `tar_dest` (default: `/home/{{user}}/Backups`)

   - Decide on Rclone or Rsync as your backup method. 

     - If you prefer to use Rclone, set `use_rclone` to `true` and define an `rclone_dest` (default: `google:/Backups`). 

       - _Note: If you have a separate Plex and Feeder setup, you may want to separate your backups into different folders (e.g. `google:/Backups/Plexbox` for your Plexbox and `google:/Backups/Feederbox` for your Feederbox)_

     - If you prefer to use Rsync, set `use_rsync` to `true` and define an `rsync_dest` (default: `rsync://somehost.com/Backups`; you can use the Rsync protocol or a folder path). 

     - Note: If both `use_rclone` and `use_rsync`are set to `true`, backups will be made to both locations, but only Rclone will be used to retrieve the backup file during restore (i.e. Rclone will take priority over Rsync during restores).

   Note: See the [[Configuring Settings | First Time Install: Configuring Settings]] wiki page for further details on all the settings listed above. 


3. Run the backup command

   ```shell
   sudo ansible-playbook cloudbox.yml --tags backup
   ```

## Scheduled Backup

This will schedule Cloudbox backups to run periodically. This is set Cron. 

There are 2 ways to set this up: 

1. [Have Cloudbox setup it up for you](#scheduling-backup-via-cloudbox), or

2. [Create a Cron task, manually](#scheduling-backup-via-cron-manually).

### Scheduling Backup via Cloudbox

1. Set the following in your [[settings.yml|First Time Install: Configuring Settings]] file:

   - `tar_dest` (default: `/home/{{user}}/Backups`)

   - Decide on Rclone or Rsync as your backup method. 

     - If you prefer to use Rclone, set `use_rclone` to `true` and define an `rclone_dest` (default: `google:/Backups`). 

       - _Note: If you have a separate Plex and Feeder setup, you may want to separate your backups into different folders (e.g. `google:/Backups/Plexbox` for your Plexbox and `google:/Backups/Feederbox` for your Feederbox)_

     - If you prefer to use Rsync, set `use_rsync` to `true` and define an `rsync_dest` (default: `rsync://somehost.com/Backups`; you can use the Rsync protocol or a folder path). 

     - Note: If both `use_rclone` and `use_rsync`are set to `true`, backups will be made to both locations, but only Rclone will be used to retrieve the backup file during restore (i.e. Rclone will take priority over Rsync during restores).

   - `cron_time` (schedule to of your preference)

   - `cron_state` to `present`

   - `pushover_app_token` and `pushover_user_key` if you wish to receive [[Pushover]] notifications during backup tasks.


   Note: See the [[Configuring Settings | First Time Install: Configuring Settings]] wiki page for further details on all the settings listed above. 


1. Run a Manual Backup Once

   Note: This step is required even if scheduled backup was enabled (i.e. `cron_state` set to `present`) when you first installed Cloudbox, since a manual backup has to be run once to create the cron job.


   1. Go into your Cloudbox folder.
 
      ```shell
      cd ~/cloudbox 
      ```

   2. Run the backup command.

      ```shell
      sudo ansible-playbook cloudbox.yml --tags backup
      ```


### Scheduling Backup via Cron, Manually

1. Edit the crontab in root.

   ```bash
   sudo crontab -e
   ```

2. To add in your cron task, you must use specify PATH variable and the full Ansible path (eg. 
   `PATH='/usr/bin:/bin:/usr/local/bin' /usr/local/bin/ansible-playbook /home/seed/cloudbox/cloudbox.yml --tags backup`).

   Examples:

   ```
   @weekly PATH='/usr/bin:/bin:/usr/local/bin' /usr/local/bin/ansible-playbook /home/seed/cloudbox/cloudbox.yml --tags backup >> /home/seed/logs/cloudbox_backup-`date +\%Y-\%m-\%d_\%H-\%M-\%S`.log 2>&1
   ```

   ```
   0 6 * * * PATH='/usr/bin:/bin:/usr/local/bin' /usr/local/bin/ansible-playbook /home/seed/cloudbox/cloudbox.yml --tags backup >> /home/seed/logs/cloudbox_backup-`date +\%Y-\%m-\%d_\%H-\%M-\%S`.log 2>&1
   ```


   **Note**: If you modify the one that Ansible creates, you must remove the comment header (`#Ansible: Backup Cloudbox`), or else Ansible will reset it back to what `settings.yml` is set to. 


# Cloudbox Restore

**Cloudbox Restore** downloads the backup .tar file and and restores it to the `/opt` folder. This can be done on the same server or brand new one, with everything exactly as you left it at the time of backup. 

We will assume you are restoring to a new / clean server. 

1. [[User Account Setup]|First Time Install: User Account Setup]] - Create a user account and login as that user. 

1. [[Download Cloudbox|First Time Install: Downloading Cloudbox]] - Install dependencies and download Cloudbox project folder.

1. [[Update the kernel|First Time Install: Updating-the-Kernel]] - update kernel.

1. Set the following in your [[settings.yml|First Time Install: Configuring Settings]] file (the bare minimum for a restore):

   - `user` (based on the user account you created in step #1)

   - `tar_dest` (default: `/home/{{user}}/Backups`)

   - Decide on Rclone or Rsync as your backup method. 

     - If you prefer to use Rclone, set `use_rclone` to `true` and define an `rclone_dest` (default: `google:/Backups`). 

       - _Note: If you have a separate Plex and Feeder setup, you may want to separate your backups into different folders (e.g. `google:/Backups/Plexbox` for your Plexbox and `google:/Backups/Feederbox` for your Feederbox)_

     - If you prefer to use Rsync, set `use_rsync` to `true` and define an `rsync_dest` (default: `rsync://somehost.com/Backups`; you can use the Rsync protocol or a folder path). 

     - Note: If both `use_rclone` and `use_rsync`are set to `true`, backups will be made to both locations, but only Rclone will be used to retrieve the backup file during restore (i.e. Rclone will take priority over Rsync during restores).

   Note: See the [[Configuring Settings | First Time Install: Configuring Settings]] wiki page for further details on all the settings listed above. 

1. Upload a copy of your rclone.conf file into `~/cloudbox/`. 

   - You can do this via sftp/scp or by running `nano ~/cloudbox/rclone.conf` and pasting the contents of your rclone.conf. 

1. Run the restore command (in `~/cloudbox`).

   ```bash
   sudo ansible-playbook cloudbox.yml --tags restore
   ```

1. Configure the rest of your [[settings.yml|First Time Install: Configuring Settings]]. 

   Note: You may use your previous settings.yml file (`/opt/settings.yml`) as a point of reference to update your new one. However, if all the variables are the same (i.e. no new or modified variables), you may just replace it with your previous one (`cp /opt/settings.yml ~/cloudbox/`).


1. [[Install Cloudbox| First Time Install: Installing Cloudbox]].

After install, everything will be as it was at the time of backup.