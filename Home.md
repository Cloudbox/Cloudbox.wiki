_Last updated on Jan 29, 2019._

**WARNING: The Wiki has not caught up yet with the latest release.**


## Basics ##
1. [[Introduction|Basics: Introduction]]
1. [[Cloudbox Install Types|Basics: Cloudbox Install Types]]
1. [[Cloudbox Paths|Basics: Cloudbox Paths]]
1. [[Accessing Cloudbox Apps|Basics: Accessing Cloudbox Apps]]


## Prerequisites ##
1. [[Presumptions|Prerequisites: Presumptions]]
1. [[Server|Prerequisites: Server]]
1. [[Domain Name|Prerequisites: Domain Name]]
1. [[Cloudflare|Prerequisites: Cloudflare]] (Optional, but recommended)
1. [[Cloud Storage|Prerequisites: Cloud Storage]]
1. [[Plex|Prerequisites: Plex]] / [[Emby|Prerequisites: Emby]] - Account
1. [[Usenet vs. BitTorrent|Prerequisites: Usenet vs BitTorrent]]


## Install Cloudbox ##


<details open><summary><strong>Cloudbox</strong></summary>

1. [[User Account|Install: User Account]]
1. [[Dependencies|Install: Dependencies]]
1. [[Ansible Vault|Install: Ansible Vault]] (Optional, but recommended)
1. [[Settings|Install: Settings]]
   - [[accounts.yml|Install: accounts.yml]]
   - [[settings.yml|Install: settings.yml]]
1. [[Cloudbox|Install: Cloudbox]]
1. Application Setup
    1. [[Rclone|Install: Rclone|Install: Rclone]]
    1. [[Plexdrive|Install: Plexdrive]]
    1. [[NZBGet|Install: NZBGet]]
    1. [[ruTorrent|Install: ruTorrent]]
    1. [[NZBHydra2|Install: NZBHydra2]]
    1. [[Jackett|Install: Jackett]]
    1. [[Plex Media Server|Install: Plex Media Server]]
    1. [[Plex Autoscan|Install: Plex Autoscan]]
    1. [[Sonarr|Install: Sonarr]]
    1. [[Radarr|Install: Radarr]]
    1. [[PlexPy (Tautulli)|Install: PlexPy (Tautulli)]]
    1. [[Ombi|Install: Ombi]]
    1. [[Portainer|Install: Portainer]]
    1. [[Organizr|Install: Organizr]]
</details>


## Install Feederbox / Mediabox  ##

<details><summary><strong>Feederbox</strong> (do this first)</summary>

1. [[User Account|Install: User Account]]
1. [[Dependencies|Install: Dependencies]]
1. [[Ansible Vault|Install: Ansible Vault]] (Optional, but recommended)
1. [[Settings|Install: Settings]]
   - [[accounts.yml|Install: accounts.yml]]
   - [[settings.yml|Install: settings.yml]]
1. [[Feederbox|Install: Feederbox]]
1. Application Setup
    1. [[Rclone|Install: Rclone|Install: Rclone]]
    1. [[Plexdrive|Install: Plexdrive]]
    1. [[NZBGet|Install: NZBGet]]
    1. [[ruTorrent|Install: ruTorrent]]
    1. [[NZBHydra2|Install: NZBHydra2]]
    1. [[Jackett|Install: Jackett]]
    1. [[Sonarr|Install: Sonarr]]
    1. [[Radarr|Install: Radarr]]
    1. [[Portainer|Install: Portainer]]
    1. [[Organizr|Install: Organizr]]

</details>

<br />


<details><summary><strong>Mediabox</strong></summary>

1. [[User Account|Install: User Account]]
1. [[Dependencies|Install: Dependencies]]
1. [[Ansible Vault|Install: Ansible Vault]] (Optional, but recommended)
1. [[Settings|Install: Settings]]
   - [[accounts.yml|Install: accounts.yml]]
   - [[settings.yml|Install: settings.yml]]
1. [[Mediabox|Install: Mediabox]]
1. Application Setup
    1. [[Rclone|Install: Rclone]]
    1. [[Feeder Mount]]
    1. [[Plexdrive|Install: Plexdrive]]
    1. [[Plex Media Server|Install: Plex Media Server]]
    1. [[Plex Autoscan|Install: Plex Autoscan]]
    1. [[PlexPy (Tautulli)|Install: PlexPy (Tautulli)]]
    1. [[Ombi|Install: Ombi]]

</details>






## Recommended Reading ##
- [[Cloudplow]] (Media Uploader)
- [[Updating Cloudbox]]
- [[Updating Cloudbox Apps]]
- [[Migrating Cloudbox]]
- [[Settings Updater]]

## Backup and Restore  ##
- [[ Backup and Restore | Cloudbox Backup and Restore]]
- [[ Settings | Cloudbox Backup and Restore Settings]]
- [[ Scheduling | Cloudbox Backup and Restore Scheduling]]
- [[Migrating Cloudbox]]

## More Information ##
- [[Settings Updater]]
- [[Ansible Vault Primer]]
- [[Plex Access Token]]
- [[Plex Library Section IDs]]
- [[Plex Autoscan Extras]]
- [[Pushover]]
- [[Google Drive API Client ID and Client Secret]]
- [[Useful Docker Commands]]
- [[Add Your Own Docker Container into Cloudbox]]
- [[Revoking SSL Certificates]]
- [[Feeder Mount]]
- [[Adding a Subdomain|Adding a Subdomain]]
- [[HTTP Auth Support|HTTP Auth Support]]

## Advanced Configuration ##
- [[Customizing Plex Libraries]]
- [[adv_settings.yml|adv_settings.yml]]



## Experimental ##
- [[Downloading into the unionfs mount]]



## Extras ##

- [[Emby|Extras: Emby]]
- [[Nextcloud|Extras: Nextcloud]]
- [[Resilio Sync|Extras: Resilio Sync]]
- [[Plex Dupefinder|Extras: Plex Dupefinder]]
- [[Heimdall|Extras: Heimdall]]
- [[NZBHydra v1|Extras: NZBHydra]]
- [[Plex Requests|Extras: Plex Requests]]
- [[Sickbeard MP4 Automator|Extra: Sickbeard MP4 Automator]]

#### Docs coming soon for ... ####
- Sonarr4K
- Radarr4K
- [[Traktarr|Extras: Traktarr]]


## Misc Guides ##
- [[Nativefier]] (Create desktop apps for Cloudbox)

## Reference ##
- [[Cloudbox Paths|Reference: Cloudbox Paths]]
- [[Cloudbox Ansible Tags|Reference: Cloudbox Ansible Tags]]
- [[Cloudbox Tools|Reference: Cloudbox Tools]] (work in progress)
- [[Cloudbox Ports|Reference: Cloudbox Ports]]
- [[Cloudbox Config Files|Reference: Cloudbox Config Files]]

## Troubleshooting ##
- [[FAQ]]
- [[Logs]]

## Links ##
- [Website](https://cloudbox.works)
- [Reddit](https://reddit.com/r/Cloudbox)
- [Discord](https://discord.io/cloudbox)

## Community Project
- [Repo](https://github.com/Cloudbox/Community)
- [Wiki](https://github.com/Cloudbox/Community/wiki)

## External Links ##
- [How to enable iGPU for Hetzner.com servers](https://github.com/desimaniac/docs/blob/master/enable_igpu_on_hetzner.md) (to enable hardware accelerated transcoding in Plex/Emby)