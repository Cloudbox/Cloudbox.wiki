## Notes

- `yes` and `no` can be interchanged with `true` and `false`, respectively.


## Config

- **local**

   - `enable` 

     - Keep the most recent backup, locally. 

     - Default is `yes`.

  - `desination` 

     - Path for local backups (tarballs). 

     - Default is `/home/{{user}}/Backups`.

     - _Note: Having `{{user}}` in the path tells Ansible to fill in the username, automatically. You do not need to fill in your actual username._

- **rclone**

   - `enabled` 
 
     - Enable/disable cloud backups. 

     - Options are `yes` or `no`. Default is `no`.

  - `desination`

    - Path for cloud backups (e.g. Google Drive). Older backups are stored in the `archived` folder. 

    - If you use a Feederbox/Mediabox setup, you may want to change your paths to `google:/Backups/Feederbox` and `google:/Backups/Mediabox`, respectively.

    - Default is `google:/Backups/Cloudbox`.


- **rsync**

   - `enabled`

     - Enable/disable Rsync backups. 

     - Options are `yes` or `no`. 

     - Default is `no`.

  - `desination`

    - Path for Rsync backups. Only the most recent backup is kept.

- **cron**

  - `cron_time`

    - How often to backup should run (when `cron_state` is set to `present`). 

    - Options are: `reboot`, `yearly`, `annually`, `weekly`, `daily`, `hourly`. 

    - Default is `weekly`.

  - `cron_state`

    - Enable/disable automatic backups. 

    - Options are `absent` or `present`. Default is `absent`.

- **vault service** 

  - Uploads config files to [[Cloudbox Restore Vault Service|FAQ#what-is-cloudbox-restore-vault-service]]. If any of the fields below are blank, the Vault Service will be disabled. For more details, see [[here|FAQ#what-is-cloudbox-restore-vault-service]].

  - `user`

    - Username for Vault Service.

    - Tip: Use something like `domain.com` or `feederbox.domain.com`/`mediabox.domain.com` for easy to remember username. 

    - Note: This username is hashed on the client-side and never sent to the Vault Service in raw format.

  - `pass`

    - Password for Vault Service.