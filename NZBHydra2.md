

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

- [Intro](#intro)
- [URL](#url)
- [Setup](#setup)
- [API](#api-key)

<!-- /TOC -->

## Intro


[NZBHydra2](https://github.com/theotherp/nzbhydra2), by _TheOtherP_, is a meta search tool for NZB indexers. It provides easy access to a number of NZB indexers. You can search all your indexers from one place and use it as indexer source for tools like Sonarr or CouchPotato.


![](https://i.imgur.com/gjciEYd.png)

Login and NZBGet settings are preset out of the box. You will need to fill in your NZB indexers or [migrate](https://i.imgur.com/CneRSWw.png) them from NZBHydrav1. 

> Personal tip: <br />
I add all my indexers in to NZBHydra AND separately into Sonarr/Radarr as well. However, I do not connect add NZBHydra into Sonarr/Radarr. I do this because I like seeing the the indexer source during manual lookups vs a generic "NZBHydra". Instead, I use NZBHydra as a separate tool for manual downloads by sending NZBs directly to NZBGet.


## URL

- URL to access NZBHydra2, visit https://nzbhydra2._yourdomain.com._

## Setup

Enter setup by clicking on "Config" at the top.

- Indexers:

    - Add your indexers. Be sure to click "Save" when done.




## API Key

To find the NZBHydra API Key, go to "Config" --> "Main". This will be used later in [[Sonarr|First-Time-Install: Sonarr#nzbhydra]] and [[Radarr|First-Time-Install: Radarr#nzbhydra]].