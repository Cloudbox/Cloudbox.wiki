
##  Overview of settings.yml ##


```yaml
---
downloads:
  nzbs: /mnt/local/downloads/nzbs
  torrents: /mnt/local/downloads/torrents
nzbget: 
  downloads: (new users leave this blank)
rutorrent:
  downloads: (new users leave this blank)
plex:
  tag: public
  transcodes: /home/{{user}}/transcodes
rclone:
  version: latest
shell: zsh
```
## Editing settings.yml ##


1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file in nano:

   ```bash
   nano settings.yml
   ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.



##  Options in settings.yml

Choose one of the following:

  - [[HTML Page|https://cloudbox.works/wiki/settings_yml.html]] (better format)
  - [[Wiki Page|Options in settings.yml]]


## Deprecated Options in settings.yml

The following options are deprecated and will be removed in the future. New users should ignore them (i.e. leave them blank, but not totally remove them). 

```yaml
nzbget:
  downloads:
rutorrent:
  downloads:
```




