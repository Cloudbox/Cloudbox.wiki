

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

- [Intro](#intro)
- [URL](#url)
- [Install](#install)
- [Setup](#setup)
- [Sonarr](#sonarr)
- [Radarr](#radarr)
- [API](#api-key)

<!-- /TOC -->

## Intro


[NZBHydra](https://github.com/theotherp/nzbhydra) (by TheOtherP) is a meta search tool for NZB indexers. It provides easy access to a number of NZB indexers. You can search all your indexers from one place and use it as indexer source for tools like Sonarr or CouchPotato.


![](https://i.imgur.com/FZnV0Ru.png)

---

_Note: By default, Cloudbox will install NZBHydra2, as NZBHydra v1 is no longer being developed. But it is available to users who still want to use it._

---

Three Ways to setup NZB indexers: 

1) Setup your NZB indexers here and then just add NZBHydra into Sonarr and Radarr (benefit of having to enter them in only once).

2) Skip this page and setup all your NZB Indexers directly into Sonarr and Radarr (benefit of seeing indexer sources during manual lookups in Sonarr and Radarr). 

3) Setup your indexers in Sonarr and Radarr, directly. But also, setup your indexers in NZBHydra to use as a separate tool for manual downloads, by sending NZBs directly to NZBGet. 


---

To Setup NZBHydra, follow the steps below.







## URL

- To access NZBHydra: https://nzbhydra._yourdomain.com_

## Install

### 1. Add Subdomain for NZBHydra

- See [[Adding a Sub-Domain|Adding a Sub-domain]] on how to add the subdomain `nzbhydra` to your DNS provider.

- _Note: You can skip this step if you are using [[Cloudflare|Prerequisites: Cloudflare]] with Cloudbox._


### 2. Install NZBHydra

- Run the following commands:

  ```bash
  cd ~/cloudbox/
  sudo ansible-playbook cloudbox.yml --tags nzbhydra
  ```


## Setup

Enter setup by clicking on "Config" at the top.

### 1. Authorization

1. Change "Auth type" to `Login form`.

1. Set all the options below to `ON`.
1. Click "Add new user".
1. Fill in your username and password.
1. Click "Save" (top right).

 ![](https://i.imgur.com/IAxSk4P.png)

### 2. Indexers

- Add your indexers. Be sure to click "Save" when done.

### 3. Downloaders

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

To find the NZBHydra API Key, go to "Config" --> "Main". This will be used later.


## Sonarr



1. Open Sonarr: https://sonarr._yourdomain.com_

1. Go to "Settings" -> "Indexers".

1. Click Add Indexer (`+`).

1. Select "Newznab".

1. Add the following:

   1. Name: NZBHydra

   1. Enable RSS Sync: _Your Preference_

   1. Enable Search: _Your Preference_

   1. URL: `http://nzbhydra:5075`

   1. API Key: _Your NZBHydra API Key_.

   1. Additional Parameters: _Leave Blank_

1. Your settings will look like this:

    ![Sonarr NZBHydra2](https://i.imgur.com/lQeKy7w.png)

1. Click "Save" to add NZBHydra.

Note: The "Test" will keep failing until you add an indexer in NZBHydra.


## Radarr


1. Open Radarr: https://radarr._yourdomain.com_

1. Go to "Settings" -> "Indexers".

1. Click Add Indexer (`+`).

1. Select "Newznab".

1. Add the following:

   1. Name: NZBHydra

   1. Enable RSS Sync: _Your Preference_

   1. Enable Search: _Your Preference_

   1. URL: `http://nzbhydra:5075`

   1. API Key: _Your NZBHydra API Key_.

   1. Additional Parameters: _Leave Blank_

1. Your settings will look like this:

    ![Radarr NZBHydra](https://i.imgur.com/ZWYqzCS.png)

1. Click "Save" to add NZBHydra.

Note: The "Test" will keep failing until you add an indexer in NZBHydra.
