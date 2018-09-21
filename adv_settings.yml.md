\- Work in Progress \-

## Forward

Modifying adv_settings.yml is only required if there is an option you need to change from the default setup (e.g. custom subdomain for Ombi) or an optional app requires some extra setup parameters (e.g. Telly).  


##  Overview of adv_settings.yml ##


```yaml
---
shell: zsh
plex:
  open_port: no
  force_auto_adjust_quality: no
  allow_high_output_bitrates: no
organizr:
  direct_domain: no
ombi:
  subdomain: ombi
plexrequests:
  subdomain: plexrequests
telly:
  playlist: "/opt/telly/file.m3u or URL2M3U"
  streams: "1"
  log_requests:
```
## Editing adv_settings.yml ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file in nano:

   ```bash
   nano adv_settings.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.



##  Options in adv_settings.yml

Choose one of the following:

  - [[HTML Page|https://cloudbox.rocks/wiki/adv_settings_yml.html]] (better format)
  - [[Wiki Page|Options in adv_settings.yml]]




