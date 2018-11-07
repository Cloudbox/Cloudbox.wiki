(work in progress)


## Introduction


Sends autodl-irssi feed to Sonarr/Radarr. 


## New ARRpush Script (arrpush.py)

### ruTorrent

- Click the 'autodl-irssi' icon. 

  ![](https://i.imgur.com/60VQHs1.png)

- Select 'Filters'.

  ![](https://i.imgur.com/9Ghy8jp.png)

### autodl-irssi Filters:

#### TV

- New -> TV

- Choose .torrent action: `Run Program`

- Command: 

  ```
  /scripts/torrents/arrpush.py
  ```

- Arguments: 

  ```
  "http://sonarr:8989" "API_KEY" "$(TorrentName)" "$(TorrentUrl)" "$(TorrentSize)" "$(Tracker)"
  ```


#### Movies

- New -> Movies

- Choose .torrent action: `Run Program`

- Command: 

  ```
  /scripts/torrents/arrpush.py
  ```

- Arguments: 

  ```
  "http://radarr:7878" "API_KEY" "$(TorrentName)" "$(TorrentUrl)" "$(TorrentSize)" "$(Tracker)"`
  ```
  


## Legacy ARRpush Script (arrpush.sh)

### ruTorrent

- Click the 'autodl-irssi' icon. 

  ![](https://i.imgur.com/60VQHs1.png)

- Select 'Filters'.

  ![](https://i.imgur.com/9Ghy8jp.png)

### autodl-irssi Filters:

#### TV

- New -> TV

- Choose .torrent action: `Run Program`

- Command: 

  ```
  /scripts/torrents/arrpush.sh
  ```

- Arguments: 

  ```
  sonarr "$(TorrentName)" "$(TorrentUrl)" "$(TorrentSize)" "$(Tracker)"
  ```

  Replace `API_KEY` with your Sonarr API Key.


- Example: 

  ![](https://i.imgur.com/Yg2kgOC.png)


#### Movies

- New -> Movies

- Choose .torrent action: `Run Program`

- Command: 

  ```
  /scripts/torrents/arrpush.sh
  ```

- Arguments: 

  ```
  radarr "$(TorrentName)" "$(TorrentUrl)" "$(TorrentSize)" "$(Tracker)"
  ```

  Replace `API_KEY` with your Radarr API Key.


- Example: 

  ![](https://i.imgur.com/FnGBpRG.png)


<!--

![](https://i.imgur.com/9EBRiYW.png)


for ipt
i was using
match category
TV/* and Movie/*
if i didnt have the / in movie
it was notifying radarr of XXX/Movie
which ofc i didnt want radarr being told about
so Movie/*
matches all ipt movie cats
and push those to radarr for decision




anyone who has experience with autodl
will know what todo if u just tell them
`sonarr "$(TorrentName)" "$(TorrentUrl)" "$(TorrentSize)" "$(Tracker)"`
as args
and /scripts/arrpush.sh

-->