<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

1. [Intro](#1-intro)
2. [URL](#2-url)
3. [Initial Setup](#3-initial-setup)
4. [Settings](#4-settings)
	- [Tabs](#tabs)
	- [Homepage](#homepage)

<!-- /TOC -->
---
## 1. Intro

[Organizr](https://organizr.app/) (by CauseFX) is a web-based, HTPC server organizer, that allows you to manage various tools and programs within tabs. Also supports user management, allowing for non admin users or guests to access certain web-pages via Organizr, even if it is behind HTTP authentication. 

![](https://i.imgur.com/ztDFbxZ.jpg)

## 2. URL

- To access Organizr, visit https://organizr._yourdomain_.com

## 3. Initial Setup
1.  The first time you go to the Organizr page, you will be presented with `Install Type`, `Admin Info`, `Security`, `Database` and `Verify` sections.
In the `Install Type` section select `Personal`
 
    ![Main Setup-Install-Type](https://i.imgur.com/IgStX3L.png)

1. In the `Admin Info` section enter your details such as the preferred password to log in and personal email. 
Note: it is suggested to enter your `plex username and password`
 
    ![Main Setup-Admin-Info](https://i.imgur.com/clOLSdn.png)

1. In the `Security` section enter your fill in the `Hash Key` and `Registration Password` any type of password will do but if you want a secure one then follow these steps; 
* First for the `Hash Key` you can head over to [Base64 Encode](https://www.cleancss.com/base64-encode/) and convert a string to Base64. Keep in mind the `Hash Key` can be anywhere between 3 to 30 which mean you can enter string up to 21 characters in Base64
* For the password just use any strong password you prefer, if you want a strong one then [Password Generator](https://passwordsgenerator.net/), there is no limit on the password section go crazy ;) 
* The API key should be auto-generated so no need to worry about this if the API key is throwing an error such as shorter than it suppose to be or longer it's most likely due to the web browser auto-fill, make sure it's disabled or just use another browser that doesn't have auto-fill or you don't use much e.g Internet Explorer 👀.
<br> <br>You should have something like this:

   ![Main Setup-Admin-Info](https://i.imgur.com/o7yp3YQ.png)

4. In the `Database` section enter your preferred database name (there is 30 character limit), then after that for the "Database Location" set it as `/config/www` then click test path it should be a success. 
<br> <br>You should have something like this:

   ![Main Setup-Database](https://i.imgur.com/kJlIRpY.png)

5. In the `Verify` section you will just need to confirm everything but feel free to take note of your **API** key and save it somewhere safe. After clicking finish you will be taken to a log in the page just enter the `username` and `password` you have inserted in the `Admin info` section.
<br> <br>You should have something like this:

   ![Main Setup-Database](https://i.imgur.com/wbOhf12.png)

## 4. Settings

1. You will now be taken to the main Organizr Page.

    ![Organizr](https://i.imgur.com/94QoAcd.png)

### Tabs

1. Click "Edit Tabs" on the left menu, to be taken to the "Edit Tabs" page.

    ![Edit Tabs 1](https://i.imgur.com/f8ozDau.png)

    ![Edit Tabs 2](https://i.imgur.com/ZR5p6WF.png)

1. Click "+ New Tab". You will be prompted for information regarding the tab.

    ![](https://i.imgur.com/mSPEngl.png)

1. You will need to create multiple tabs with the information below. Once you are done adding them, click "SAVE TABS".

    | Tab Name      | Tab URL                             | Icon URL                      | Active | User | Guest | No iFrame | Default |
    | ------------- | ----------------------------------- | ----------------------------- |:------:|:----:|:-----:|:---------:|:-------:|
    | Organizr      | api/?v1/homepage/page                        | images/organizr_logo.png      |   Y    |  Y   |   N   |     N     |    Y    |
    | Portainer     | https://portainer.yourdomain.com    | images/organizr.png (default) |   Y    |  Y   |   N   |     N     |    N    |
    | Sonarr        | https://sonarr.yourdomain.com       | images/sonarr.png             |   Y    |  Y   |   N   |     N     |    N    |
    | Radarr        | https://radarr.yourdomain.com       | images/radarr.png             |   Y    |  Y   |   N   |     N     |    N    |
    | NZBGet        | https://nzbget.yourdomain.com       | images/nzbget.png             |   Y    |  Y   |   N   |     N     |    N    |
    | Rutorrent     | https://rutorrent.yourdomain.com    | images/rutorrent.png          |   Y    |  Y   |   N   |     N     |    N    |
    | NZBHydra2      | https://nzbhydra2.yourdomain.com   | images/hydra.png              |   Y    |  Y   |   N   |     N     |    N    |
    | Jackett       | https://jackett.yourdomain.com      | images/jackett.png            |   Y    |  Y   |   N   |     N     |    N    |
    | Plex          | https://plex.yourdomain.com         | images/plex.png               |   Y    |  Y   |   N   |     N     |    N    |
    | PlexPy        | https://plexpy.yourdomain.com       | images/plexpy.png             |   Y    |  Y   |   N   |     N     |    N    |
    | Ombi          | https://ombi.yourdomain.com         | images/ombi.png               |   Y    |  Y   |   N   |     N     |    N    |


    ![Tab Settings](https://i.imgur.com/UgVZrAN.png)


  - Note: If Sonarr or Radarr are lagging a lot, you may set it to a specific page in each. (e.g. Sonarr: https://sonarr.yourdomain.com/calendar ; Radarr: https://radarr.yourdomain.com/activity/history)


### Homepage

1. Click "Edit Homepage" on the left menu, to be taken to the "Edit Homepage" page.

    ![Edit Homepage](https://i.imgur.com/Ed0Ir4X.png)

1. Click the Plex icon at the top.

    - Set "Plex URL": `http://plex:32400`

      - _Note: For Feederbox / Mediabox setups, you will use `https://plex.yourdomain.com:32400`._

    - Click "GET PLEX TOKEN", fill in your Plex login in the popup window, and click "Get PLEX Token".

    - Set your preferred options below.

    - Click "SAVE".

    ![  ](https://i.imgur.com/v6EdCLt.png)

1. Click the Sonarr icon at the top.

    - Set "Sonarr URL": `http://sonarr:8989`

    - Set "Sonarr API Key": [[Your Sonarr API Key|Install: Sonarr#9-retrieving-the-api-key]]

    - Click "SAVE".

    ![  ](https://i.imgur.com/YHAJFyT.png)

1. Click the Radarr icon at the top.

    - Set "Radarr URL": `http://radarr:7878`

    - Set "Radarr API Key": [[Your Radarr API Key|Install: Radarr#9-retrieving-the-api-key]]

    - Click "SAVE".

    ![  ](https://i.imgur.com/IL1moq1.png)

1. Click the NZBGet icon at the top.

    - Set "NZBGet URL": `http://nzbget:6789`

    - For "Username" / "Password": fill in your NZBGet login (see [[NZBGet|Install: NZBGet#2-setup]])

    - Click "SAVE".

    ![  ](https://i.imgur.com/zFTJ1Or.png)
