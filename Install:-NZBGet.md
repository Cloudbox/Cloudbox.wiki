[NZBGet](https://nzbget.net/) (by Andrey Prygunkov aka _hugbug_) is a very efficient, cross-platform usenet downloader.

![](https://nzbget.net/images/Web-Interface-01-Downloads.png)

## 1. Accessing NZBGet

- To access NZBGet, visit https://nzbget._yourdomain.com_

## 2. Settings


### PATHS

- Download paths have already been specified, no need to change those.

### NEWS-SERVERS

- Add your [[news servers|Prerequisites: Preferred Downloading Method#i-usenet]].

### SECURITY

- To setup a login: 

    1. Set a "ControlUsername" and "ControlPassword".

    1. Set an "AddUsername" and "AddPassword" to protect API access.

    1. Select "Form Auth" to `Yes`

    1. Click "Save" and then "Reload".

### CHECK AND REPAIR

- HealthCheck: `Delete`
  - Will keep your intermediate folder from filling up with unrepairable downloads. 

## 3. Addons

If you want to use scripts, place them in `/opt/scripts/nzb` on your server. This will be accessed from within NZBGet via `/scripts`.
