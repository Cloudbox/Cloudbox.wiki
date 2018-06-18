You can use this guide to keep your Cloudbox up-to-date with new additions/changes etc.

### Foreward

 - You will not lose your existing data (e.g. Plex/Sonarr/Radarr libraries, configs, etc) as that is stored in `/opt`.

- Your `settings.yml` and `adv_settings.yml` files will remain intact.

- Since running a Cloudbox/Mediabox/Feederbox command will reinstall Docker, some non-Cloudbox docker containers may either get stopped or removed during this process, but their config data should remain intact. 




### Update Cloudbox

1. Rerun the Dependency Installer script.

   ```bash
   curl -s https://cloudbox.rocks/install_dependencies.sh | sudo -H sh
   ```

1. Pull the latest changes.

   ```bash
   cd ~/cloudbox && git pull
   ```

   Note: If you get any errors here, see [this](FAQ#errors-during-git-pull).

1. Run the Cloudbox installer with your preferred [[tag|Basics:-Cloudbox-Install-Types]].


   ```bash
   sudo ansible-playbook cloudbox.yml --tags cloudbox
   ```

   Note: Install may quit if new changes were added into the `settings.yml` file via the _Settings Updater_. For more info, see [this](FAQ#settings-updater).


1. Reboot when the install completes.

   ```bash
   sudo reboot
   ```
