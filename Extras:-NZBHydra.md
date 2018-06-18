

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

- [Intro](#intro)
- [URL](#url)
- [Install](#install)
- [Setup](#setup)
- [API](#api-key)

<!-- /TOC -->

## Intro


[NZBHydra](https://github.com/theotherp/nzbhydra) (by TheOtherP) is a meta search tool for NZB indexers. It provides easy access to a number of NZB indexers. You can search all your indexers from one place and use it as indexer source for tools like Sonarr or CouchPotato.


![](https://i.imgur.com/FZnV0Ru.png)

---

_Note: By default, Cloudbox will install NZBHydra2. But NZBHydra v1 is still available to users who want to continue to use it._

---

3 Ways to utilize NZBHydra: 

1) Setup your NZB indexers here and then just add NZBHydra2 into Sonarr/Radarr (benefit of having to enter them in only once).

2) Skip this page and setup all your NZB Indexers directly into Sonarr/Radarr (benefit of seeing indexer sources during manual lookups in Sonarr/Radarr. 

3) Setup your indexers in Sonarr/Radarr, directly. But also, setup your indexers in NZBHydra to use as a separate tool for manual downloads, by sending NZBs directly to NZBGet. 


---

To Setup NZBHydra, follow the steps below.







## URL

- To access NZBHydra: https://nzbhydra._yourdomain.com_

## Install

### 1. Add Subdomain for NZBHydra

 - See [[Adding a Subdomain | Extras: Adding a Subdomain]] on how to add the subdomain `nzbhydra` to your DNS provider.


### 2. Install NZBHydra

- Run the following commands:

  ```bash
  cd ~/cloudbox/
  sudo ansible-playbook cloudbox.yml --tags nzbhydra
  ```


## Setup

Enter setup by clicking on "Config" at the top.

1. "Authorization":

    1. Change "Auth type" to `Login form`.

    1. Set all the options below to `ON`.
    1. Click "Add new user".
    1. Fill in your username and password.
    1. Click "Save" (top right).

    ![](https://i.imgur.com/IAxSk4P.png)

 1. Indexers:

    - Add your indexers. Be sure to click "Save" when done.

 1. Downloaders:

    1. "Add new downloader" -> "NZBGet".

    1. Fill in the following:
       - Name: NZBGet
       - Host: `nzbget`
       - Port: `6789`
       - Use SSL: `OFF`
       - Username: [[Your NZBGet Username|Install: NZBGet]]
       - Password: [[Your NZBGet Password|Install: NZBGet]]
       - Default category: _Leave Blank_ (`No category` doesn't work too well)
       - NZB access type: `Redirect to indexer`
       - NZB adding type: `Upload NZB` (works better than `Send link`)

       ![](https://i.imgur.com/n3ZV0Ki.png)

## API Key

To find the NZBHydra API Key, go to "Config" --> "Main". This will be used later in [[Sonarr|Install: Sonarr#nzbhydra]] and [[Radarr|Install: Radarr#nzbhydra]].
