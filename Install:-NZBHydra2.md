

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

- [Intro](#intro)
- [URL](#url)
- [Setup](#setup)
- [API](#api-key)

<!-- /TOC -->

## Intro


[NZBHydra2](https://github.com/theotherp/nzbhydra2), by _TheOtherP_, is a meta search tool for NZB indexers. It provides easy access to a number of NZB indexers. You can search all your indexers from one place and use it as indexer source for tools like Sonarr or CouchPotato.


![](https://i.imgur.com/gjciEYd.png)

---

3 Ways to utilize NZBHydra2: 

1) Setup your NZB indexers here and then just add NZBHydra2 into Sonarr and Radarr (benefit of having to enter them in only once).

2) Skip this page and setup all your NZB Indexers directly into Sonarr and Radarr (benefit of seeing indexer sources during manual lookups in Sonarr and Radarr). 

3) Setup your indexers in Sonarr and Radarr, directly. But also, setup your indexers in NZBHydra2 to use as a separate tool for manual downloads, by sending NZBs directly to NZBGet. 


---

To Setup NZBHydra2, follow the steps below.



## URL

- URL to access NZBHydra2, visit https://nzbhydra2._yourdomain.com_.

## Setup

- Login and NZBGet settings are preset out of the box. But you will still need to fill in your NZB indexers or [migrate](https://i.imgur.com/CneRSWw.png) them from NZBHydra v1. 

- To add in NZB indexers, enter setup by clicking on "Config" at the top and selecting "Indexers".  

- Add your indexers. 

- Be sure to click "Save" when done.



Enter setup by clicking on "Config" at the top.

### 1. Authorization:

- Login settings are preset out of the box. User the `user` / `passwd` set in [[settings.yml|Install: Settings]].

### 2. Migration

- You can migrate your previous NZBHydra v1 config by entering in the following:

  ![](https://i.imgur.com/CneRSWw.png)

### 3. Indexers:

- Add your indexers. Be sure to click "Save" when done.

### 4. Downloaders:

- NZBGet settings are preset out of the box. 




## API Key

To find the NZBHydra API Key, go to "Config" --> "Main". This will be used later in [[Sonarr|Install: Sonarr#nzbhydra]] and [[Radarr|Install: Radarr#nzbhydra]].