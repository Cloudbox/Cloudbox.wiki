

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:1 -->

- [Intro](#intro)
- [URL](#url)
- [Setup](#setup)
- [API](#api-key)

<!-- /TOC -->

## Intro


[NZBHydra2](https://github.com/theotherp/nzbhydra2), by _TheOtherP_, is a meta search tool for NZB indexers. It provides easy access to a number of NZB indexers. You can search all your indexers from one place and use it as indexer source for tools like Sonarr or CouchPotato.


![](https://i.imgur.com/FZnV0Ru.png)


> Personal tip: <br />
I add all my indexers in to NZBHydra AND separately into Sonarr/Radarr as well. However, I do not connect add NZBHydra into Sonarr/Radarr. I do this because I like seeing the the indexer source during manual lookups vs a generic "NZBHydra". Instead, I use NZBHydra as a separate tool for manual downloads by sending NZBs directly to NZBGet.


## URL

- URL to access NZBHydra2: https://nzbhydra2._yourdomain.com_

## Setup

Enter setup by clicking on "Config" at the top.

1. "Authorization":

    1. Change "Auth type" to `Login form`.

    1. Set all the options below to `ON`.
    1. Click "Add new user". 
    1. Fill in your username and password.
    1. Click "Save" (top right).
    1. Click "OK" on the "Config validation warnings" popup.

    
    ![](https://i.imgur.com/v66bXa1.png)
    ![](https://i.imgur.com/ZwDyL3R.png)

 1. Indexers:

    - Add your indexers. Be sure to click "Save" when done.

 1. Downloaders:

    1. "Add new downloader" -> "NZBGet".

    1. Fill in the following:
       - Name: NZBGet
       - Host: `nzbget`
       - Port: `6789`
       - Use SSL: `OFF`
       - Username: [[Your NZBGet Username| First-Time-Install: NZBGet]]
       - Password: [[Your NZBGet Password| First-Time-Install: NZBGet]]
       - Default category: _Leave Blank_ (`No category` doesn't work too well)
       - NZB access type: `Redirect to indexer`
       - NZB adding type: `Upload NZB` (works better than `Send link`) 
  
       ![](https://i.imgur.com/n3ZV0Ki.png)

## API Key

To find the NZBHydra API Key, go to "Config" --> "Main". This will be used later in [[Sonarr|First-Time-Install: Sonarr#nzbhydra]] and [[Radarr|First-Time-Install: Radarr#nzbhydra]].