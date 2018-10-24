<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Intro](#intro)
- [Cloudbox Backup](#cloudbox-backup)
	- [Manual Backup](#manual-backup)
	- [Scheduled Backup](#scheduled-backup)
- [Cloudbox Restore](#cloudbox-restore)


<!-- /TOC -->

---



# Intro

Backup and Restore is a built-in feature of Cloudbox that makes it easy to back-up your entire Cloudbox setup, with the ability to restore it anywhere.

_Note 1: Torrent seeding content, anything in `/mnt/`, `/home/`, or anywhere else other than the `/opt/` folder, will **NOT** be backed up (media files are moved to the cloud via [[Cloudplow]], anyway)._


_Note 2: If you wish to move your Cloudbox to another server, see [[Migrating Cloudbox]]._

<br />


| <pre>                         </pre> Items Backed UP              | <pre>     </pre> Backed Up From                   | <pre>     </pre> Restored To |
|:----------------------------- |:-------------------------------- |:----------- |
| Application Data              | `/opt/`                          | `/opt/`     |
| Ansible Config                | `~/cloudbox/ansible.cfg`         |             |
| Account Settings              | `~/cloudbox/accounts.yml`        |             |
| Cloudbox Settings             | `~/cloudbox/settings.yml`        |             |
| Cloudbox Advanced Settings    | `~/cloudbox/adv_settings.yml`    |             |
| (Custom) Backup Excludes List | `~/cloudbox/backup_excludes.txt` |             |
| Rclone Config                 | `~/.config/rclone/rclone.conf`   | `~/.config/rclone/rclone.conf`            |

# Cloudbox Backup

**Cloudbox Backup** creates a backup tarball (.tar) files for every folder in `/opt`, where all settings and configuration files are located, and uploads it to an Rclone or Rsync remote. 

Note: The following files are  are kept separately from the backup tars files for easy access:   `ansible.cfg`, `accounts.yml`, `settings.yml`, `adv_settings.yml`, `rclone.conf`, and `backup_excludes.txt` (if you had a custom one).

Backup can be ran manually, for an immediate backup, or scheduled to run periodically.

_Note: During backup, all Cloudbox managed Docker containers will shut down, i.e. Plex will be unavailable until the tar-ing up of the '/opt' folder is complete._
 
## Manual Backup

This is handy for times when you just need to make an immediate backup of your server, regardless of whether you have backup scheduler enabled or not.

1. Go into your Cloudbox folder

   ```shell
   cd ~/cloudbox
   ```

2. Make sure settings are filled out, see the [[here|Cloudbox Backup and Restore - Settings]] and [[here|Install: Settings]].

3. Run the backup command

   ```shell
   sudo ansible-playbook cloudbox.yml --tags backup
   ```

## Scheduled Backup

This will schedule Cloudbox backups to run periodically. This is set Cron.

There are 2 ways to set this up:

1. [Have Cloudbox setup it up for you](#scheduling-backup-via-cloudbox), or

2. [Create a Cron task, manually](#scheduling-backup-manually-via-cron).

### Scheduling Backup via Cloudbox

1. Make sure settings are filled out, see the [[here|Cloudbox Backup and Restore - Settings]] and [[here|Install: Settings]].

1. Run a manual backup once:

   1. Go into your Cloudbox folder.

      ```shell
      cd ~/cloudbox
      ```

   2. Run the backup command.

      ```shell
      sudo ansible-playbook cloudbox.yml --tags set-backup
      ```


### Scheduling Backup Manually via Cron

1. Edit the crontab for the user.

   ```bash
   crontab -e
   ```

2. To add in your cron task, add the following after your desired cron schedule (replace `seed` with your user name):

   ```
   sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/cloudbox.yml' --tags backup --skip-tags settings >> '/home/seed/logs/cloudbox_backup.log' 2>&1
   ```

3. Examples:

   -  Weekly (At Midnight Every Sunday):
   
      ```
      @weekly sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/cloudbox.yml' --tags backup --skip-tags settings >> '/home/seed/logs/cloudbox_backup.log' 2>&1
      ```

   - At 6:00 AM Every Morning:
     ```
     0 6 * * * sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/cloudbox.yml' --tags backup --skip-tags settings >> '/home/seed/logs/cloudbox_backup.log' 2>&1
     ```

   - For more scheduling examples, visit https://crontab.guru/.

- **Note**: If you modify the one that Ansible creates [automatically](#scheduling-backup-via-cloudbox), you must remove/replace the comment header (`#Ansible: Backup Cloudbox`), or else Ansible will reset it back to what [[settings.yml|Install: Settings]] is set to.

   


# Cloudbox Restore

**Cloudbox Restore** downloads the backup tarball files and and restores it to the `/opt` folder (this is done automatically and requires no manual intervention). Backup can be restored on the same server or brand new one, with everything exactly as you left it at the time of backup.

Steps below assume you are restoring to a new / wiped server.

1. [[Create a user account|Install: User Account]] and login as that user.

1. [[Install dependencies and download the Cloudbox project folder|Install: Dependencies]].

1. [[Update the kernel|Install: Kernel]] (if required).

1. Drop in the following files, into the `~/cloudbox` folder:

   - `ansible.cfg`

   - `accounts.yml`

   - `settings.yml`
   
   - `adv_settings.yml`

   - `rclone.conf`

   - `backup_exludes.txt` (if you had a custom one)

   _Note 1: These files were backed up separately from the backup tarball files so they can easily be copied here._

   _Note 2: During the restore process, the `rclone.conf` file will be moved to `~/.config/rclone/rclone.conf`._

   _Note 3: The `/opt` folder gets downloaded/restored automatically in the next step, and requires no manual intervention._

1. Run the restore command (in `~/cloudbox`).

   ```bash
   sudo ansible-playbook cloudbox.yml --tags restore
   ```


1. Install [[Cloudbox|Install: Cloudbox]], [[Mediabox|Install: Mediabox]], or [[Feederbox|Install: Feederbox]].

1. Install any extra containers you had previously.

1. All application data will be restored, just as it was before the backup was made. 