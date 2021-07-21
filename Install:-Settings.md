

| Settings  | User Setup Required | Description |
|:-----------|:------------|:------------|
| [[accounts.yml\|Install: accounts.yml]] | Yes | Login info and API keys. |
| [[settings.yml\|Install: settings.yml]] | No (use defaults) | Download paths and backup config. |

These files are read by the ansible scripts that do the install.  If you make changes, you will need to run the relevant tags to make those changes take effect.

NOTE: At this step you can also configure advanced settings: https://github.com/Cloudbox/Cloudbox/wiki/adv_settings.yml
In advanced settings, you can do the following and more:
1) specify a new timezone (use "timedatectl list-timezones" to list timezones)
2) specify if you want organizr to be reachable via DOMAIN.TLD rather than organizr.DOMAIN.TLD