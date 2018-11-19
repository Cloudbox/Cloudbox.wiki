
- **local**

   - `keep_local_copy`: Option to keep the most recent backup, locally. Default is `true`.

  - `desination`: Path for local backups (tarballs). Default is `/home/{{user}}/Backups`.

     _Note: Having `{{user}}` in the path tells Ansible to fill in the username, automatically. You do not need to fill in your actual username._

- **rclone**

   - `enabled`: Option to enable/disable cloud backups. Options are `true` or `false`. Default is `false`.

  - `desination`: Path for cloud backups (e.g. Google Drive). Older backups are stored in the `archived` folder. Default is `google:/Backups/Cloudbox`.

     _Note: If you use a Feederbox/Mediabox setup, you may want to change your paths to `google:/Backups/Feederbox` and `google:/Backups/Mediabox`, respectively._ 

- **rsync**

   - `enabled`: Option to enable/disable Rsync backups. Options are `true` or `false`. Default is `false`.

  - `desination`: Path for Rsync backups. Only the most recent backup is kept.

- **cron**

  - `cron_time`: How often to backup should run (when `cron_state` is set to `absent`). Options are `reboot`, `yearly`, `annually`, `weekly`, `daily`, or `hourly`. Default is `weekly`.

  - `cron_state`: Option to enable/disable automatic backups. Options are `absent` or `present`. Default is `absent`.

