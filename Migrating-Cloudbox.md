This guide will outline some basic steps to copy/move your Cloudbox setup to another server and/or another domain name.

Listed below are some scenarios and their migration steps.


## Move Cloudbox to Another Server and Keep the Same Domain Name

### Previous Server

1. [Backup](Cloudbox-Backup-and-Restore#cloudbox-backup) your current Cloudbox server.


### New Server

1. Point the DNS to the new server. 

   _Note: This step is not needed if you are using Cloudflare with Cloudbox._

1. [Restore](Cloudbox-Backup-and-Restore#cloudbox-restore) Cloudbox to the new server (skip step #7).

1. Run the [[Cloudbox Installer|Install: Cloudbox]].

1. Update [[Plex Autoscan URL|Install: Plex Autoscan#3-obtaining-the-plex-autoscan-url]] in [[Sonarr|Install: Sonarr#plex-autoscan]], [[Radarr|Install: Radarr#plex-autoscan]], and [[Lidarr|Extras: Lidarr#plex-autoscan]].




## Move Cloudbox to Another Server and Change the Domain Name

### Previous Server


1. [Backup](Cloudbox-Backup-and-Restore#cloudbox-backup) your current Cloudbox server.

1. [[Revoke|Revoking SSL Certificates]] your domain's SSL certificates.<sup name="a1">[\[1\]](#f1) </sup>

1. [Restore](Cloudbox-Backup-and-Restore#cloudbox-restore) Cloudbox to the new server (skip step #7).

### New Server

1. Point the new domain's [[DNS|Prerequisites: Domain Name]] to your new server. 

1. [Restore](Cloudbox-Backup-and-Restore#cloudbox-restore) Cloudbox to the new server (skip step #7).

1. Add in your new domain name into [[settings|Install: Settings]].

1. If you are using Cloudflare: 

   1. Register your domain with [[Cloudflare|Prerequisites: Cloudflare]].

   2. Add Cloudflare API into [[settings|Install: Settings]].

1. Replace the domain name in app specific config files:

   - `/opt/cloudplow/config.json`

   - `/opt/emby/config/system.xml` (only if installed)

   - `/opt/motd/config.json`

   - `/opt/plex_dupefinder/config.json` (only if installed)

   - `/opt/plex_patrol/settings.ini` (only if installed)

   - `/opt/sabnzbd/app/sabnzbd.ini` (only if installed)

1. Run the [[Cloudbox Installer|Install: Cloudbox]].

1. Update [[Plex Autoscan URL|Install: Plex Autoscan#3-obtaining-the-plex-autoscan-url]] in [[Sonarr|Install: Sonarr#plex-autoscan]], [[Radarr|Install: Radarr#plex-autoscan]], and [[Lidarr|Extras: Lidarr#plex-autoscan]].



## Keep Cloudbox on the Same Server but Change the Domain Name

1. [Backup](Cloudbox-Backup-and-Restore#cloudbox-backup) your current Cloudbox server (Optional, but recommended).

1. [[Revoke|Revoking SSL Certificates]] your domain's SSL certificates.<sup name="a1">[\[1\]](#f1) </sup>

1. Point the new domain's [[DNS|Prerequisites: Domain Name]] to your current server. 

1. Replace the domain name in [[Cloudbox settings|Install: Settings]].

1. If you are using Cloudflare: 

   1. Register your domain with [[Cloudflare|Prerequisites: Cloudflare]].

   2. Add Cloudflare API into [[settings|Install: Settings]].

1. Replace the domain name in app specific config files:

   - `/opt/cloudplow/config.json`

   - `/opt/emby/config/system.xml` (only if installed)

   - `/opt/motd/config.json`

   - `/opt/plex_dupefinder/config.json` (only if installed)

   - `/opt/plex_patrol/settings.ini` (only if installed)

   - `/opt/sabnzbd/app/sabnzbd.ini` (only if installed)

1. Run the [[Cloudbox Installer|Install: Cloudbox]].

1. Update [[Plex Autoscan URL|Install: Plex Autoscan#3-obtaining-the-plex-autoscan-url]] in [[Sonarr|Install: Sonarr#plex-autoscan]], [[Radarr|Install: Radarr#plex-autoscan]], and [[Lidarr|Extras: Lidarr#plex-autoscan]].





---


<sup><b name="f1">[1](#a1)</b> This will free up the domain name from Let’s Encrypt and you will be able to use it in the future without having to wait for the previous certificates to expire (~90 days). </sup>
