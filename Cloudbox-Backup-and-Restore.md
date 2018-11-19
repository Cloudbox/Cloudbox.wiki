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

_Note 1: Only app data located in '/opt' and relevant config files are backed up. More more details, see [here](FAQ#what-is-backed-up)._

_Note 2: If you wish to move your Cloudbox to another server via Backup / Restore, see [[Migrating Cloudbox]]._

# Cloudbox Backup

**Cloudbox Backup** backs up the Docker container app data (i.e. `/opt`), and all relevant config files, and uploads it to an Rclone or Rsync remote (if they are enabled).


Backup can be ran manually, for an immediate, one-time backup, or scheduled to run periodically.

_Note: During backup, all Cloudbox managed Docker containers will be shut down  (i.e. Plex will be unavailable) while the tarball files are being made._


## Manual Backup

This is handy for times when you just need to make an immediate backup of your server, regardless of whether you have backup scheduler enabled or not.

1. Go into your Cloudbox folder

   ```shell
   cd ~/cloudbox
   ```

2. Make sure settings are filled out, see the [[here|Cloudbox Backup and Restore Settings]].

3. Run the backup command

   ```shell
   sudo ansible-playbook backup.yml
   ```

## Scheduled Backup

This will schedule Cloudbox backups to run periodically. This is set Cron.

There are 2 ways to set this up:

1. [Have Cloudbox setup it up for you](#scheduling-backup-via-cloudbox), or

2. [Create a Cron task, manually](#scheduling-backup-manually-via-cron).

### Scheduling Backup via Cloudbox

1. Make sure settings are filled out, see the [[here|Cloudbox Backup and Restore Settings]].

1. Set the backup into cron:

   1. Go into your Cloudbox folder.

      ```shell
      cd ~/cloudbox
      ```

   2. Run the backup command.

      ```shell
      sudo ansible-playbook backup.yml --tags set-backup
      ```


### Scheduling Backup Manually via Cron

1. Edit the crontab for the user.

   ```bash
   crontab -e
   ```

2. To add in your cron task, add the following after your desired cron schedule (replace `seed` with your user name):

   ```
   sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/backup.yml' >> '/home/seed/logs/cloudbox_backup.log' 2>&1
   ```
 
   **Note**: If you modify the one that Ansible creates [automatically](#scheduling-backup-via-cloudbox), you must remove/replace the comment header: (`#Ansible: Cloudbox Backup`), or else Ansible will keep resetting it.

3. Examples:

   -  Weekly (At Midnight Every Sunday):
   
      ```
      @weekly sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/backup.yml' >> '/home/seed/logs/cloudbox_backup.log' 2>&1
      ```

   - At 6:00 AM Every Morning:
     ```
     0 6 * * * sudo PATH='/usr/bin:/bin:/usr/local/bin' env ANSIBLE_CONFIG='/home/seed/cloudbox/ansible.cfg' '/usr/local/bin/ansible-playbook' '/home/seed/cloudbox/backup.yml' >> '/home/seed/logs/cloudbox_backup.log' 2>&1
     ```

   - For more scheduling examples, visit https://crontab.guru/.

  


# Cloudbox Restore

**Cloudbox Restore** downloads the backup from the cloud (if Rclone or Rsync were enabled) and restores it to the `/opt` folder (this is done automatically and requires no manual intervention). 

If a local backup (e.g. `/opt` tarball files) already exists in the backup folder, those tarball files will be used instead. 

Backup can be restored on the same server or brand new one, with everything exactly as you left it at the time of backup. See [[Migrating Cloudbox]] for more info._

Steps below assume you are restoring to a new / wiped server.

1. [[Create a user account|Install: User Account]] and login as that user.

1. [[Install dependencies and download the Cloudbox project folder|Install: Dependencies]].

1. If you had the Vault Service enabled in [[settings|Cloudbox-Backup-and-Restore-Settings]], restore the config files into `~/cloudbox` folder.

   ```
   curl -s https://cloudbox.works/vault.sh | bash -s 'VAULT USERNAME' 'VAULT PASSWORD'
   ```
1. <details><summary>If you did not enable the Vault Service (i.e. left <code>user</code> and <code>pass</code> fields blank in [[settings|Cloudbox-Backup-and-Restore-Settings]])...</summary> <br/>
   <ul>
     <li>Find the following files in your backup and drop them into the <code>~/cloudbox</code> folder:</li> <br/>
         <ul>
         <li><code>ansible.cfg</code></li> <br/>
         <li><code>accounts.yml</code></li> <br/>
         <li><code>adv_settings.yml</code></li> <br/>
         <li><code>rclone.conf</code></li> <br/>
         <li><code>ansible.cfg</code></li> <br/>
         </ul>
   <li><i>Note 1: These files were backed up separately from the backup tarball files so they can easily be copied here.</i></li> <br/>
   <li><i>Note 2: During the restore process, the <code>rclone.conf</code> file will be moved to <code>~/.config/rclone/rclone.conf</code>.</i></li> <br/>
   <li><i>Note 3: The <code>/opt</code> folder gets downloaded/restored automatically in the next step, and requires no manual intervention.</i></li> <br/>
   </ul>
   <br/></details>


1. Run the restore command (in `~/cloudbox`).

   ```bash
   sudo ansible-playbook cloudbox.yml --tags restore
   ```


1. Install the relevant Cloudbox type: [[Cloudbox|Install: Cloudbox]], [[Mediabox|Install: Mediabox]], or [[Feederbox|Install: Feederbox]].

1. Install any extra (i.e. not-default) containers you had installed previously.

1. All applications and their data will now be restored.