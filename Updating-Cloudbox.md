You can use this guide to keep your Cloudbox up-to-date with new additions/changes etc.

### Foreward

- You will not lose your existing data (e.g. Plex libraries, Sonarr/Radarr db, configs, etc) as that is stored in `/opt`.

- Your `ansible.cfg`, `accounts.`yml, `settings.yml`, and `adv_settings.yml` files will remain intact.

- Since Docker itself may be updated during this process, some non-Cloudbox docker containers _may_ either get stopped or removed during this process, but their persistent config data should remain intact. 




### Update Cloudbox

1. Rerun the Dependency Installer script.

   ```bash
   curl -s https://cloudbox.rocks/dep.sh | sudo -H sh
   ```

1. Pull the latest changes.

   ```bash
   curl -s https://cloudbox.rocks/repo.sh | bash
   ```

   Note: If you get any errors here, see [this](FAQ#errors-during-git-pull).

1. Run the Cloudbox installer with your preferred [[tag|Basics:-Cloudbox-Install-Types]].


   ```bash
   sudo ansible-playbook cloudbox.yml --tags cloudbox
   ```

   Note: Install may quit if new changes were added into any of the `.yml` (e.g. `settings.yml`) files via the _[[Settings Updater]]_. Check the the updated `.yml` file and re-start the install.


1. Reboot when the install completes.

   ```bash
   sudo reboot
   ```