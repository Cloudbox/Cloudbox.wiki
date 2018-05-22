You can use this guide to keep your Cloudbox up-to-date with new additions/changes etc.

### Foreward

 - You will not lose your existing data (e.g. Plex/Sonarr/Radarr libraries, configs, etc) as that is stored in `/opt`, but it is still prudent to have a recent [[backup|Cloudbox-Backup-and-Restore#cloudbox-backup]], anyway.

 - You will not lose any custom/extra Docker containers you have installed since only Cloudbox related apps and Docker containers are rebuilt.

- Your `settings.yml` file will remain intact.


### How to Update Cloudbox

1. Pull the latest changes.

   ```bash
   cd ~/cloudbox && git pull
   ```

   Note: If you get any errors here, see [this](FAQ#errors-during-git-pull).

1. Run the Cloudbox installer with your preferred [["tag"|First Time Install: Installing-Cloudbox]].


   ```bash
   sudo ansible-playbook cloudbox.yml --tags full
   ```

   Note: Install may quit if new changes were added into the `settings.yml` file via the _Settings Updater_, see [this](FAQ#settings-updater).


1. Reboot when the install completes.

   ```bash
   sudo reboot
   ```
