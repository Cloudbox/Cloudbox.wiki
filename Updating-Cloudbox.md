You can use this guide to keep up with new additions/changes with Cloudbox.

### Foreward

- You will not lose your existing data (e.g. Plex libraries, Sonarr/Radarr db, configs, etc) as that is stored in `/opt`.

- The follow settings files will remain intact: 

  - `ansible.cfg`
  - `accounts.yml`
  - `settings.yml`
  - `adv_settings.yml`
  - `backup_config.yml`
  - `backup_excludes.txt` (if it exists)

- Since Docker itself may be updated during this process, some non-Cloudbox docker containers _may_ either get stopped or removed during this process, but their persistent config data should remain intact. 




### Update Cloudbox

1. Run [[dependency installer|Install: Dependencies#1-install-dependencies]] script.

   ```bash
   curl -s https://cloudbox.works/scripts/dep.sh | sudo -H sh
   ```

1. [[Pull|Install: Dependencies#2-download-cloudbox-repository]] the latest changes.

   ```bash
   curl -s https://cloudbox.works/scripts/repo.sh | bash >/dev/null && cd ~/cloudbox
   ```

1. Run the Cloudbox installer with your preferred [[tag|Basics:-Cloudbox-Install-Types]] (`cloudbox`, `mediabox`, or `feederbox`). Add any "non-default" roles onto the list of tags, separated by a comma. 
   
   Examples:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags cloudbox
   ```

   ```bash
   sudo ansible-playbook cloudbox.yml --tags cloudbox,emby,plexrequests
   ```

   _Note: Install may quit if new changes were added into any of the `.yml` files (e.g. `settings.yml`) via the [[Settings Updater]] role. If this happens, check the the updated `.yml` file for the new additions and re-start the install._


1. Reboot when the install completes.

   ```bash
   sudo reboot
   ```