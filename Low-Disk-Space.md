# Why is my disk full?

First, a quick refresher on how the system works:

### _NOTE: Everything here is assuming the default configuration!_

Your downloader puts files in '/mnt/local/downloads'.

Sonarr/Radarr move [usenet] or copy [default torrent] these files to `/mnt/local/Media`.

_[They’re actually moving files to `/mnt/unionfs/Media`, but the mergerfs config puts them in `/mnt/local/Media`]_

Once `/mnt/local/Media` hits 200GB, `cloudplow` uploads the contents to your cloud drive.

_[Once that’s complete they will show up in `/mnt/remote/Media`]_

Chances are, if your disk is full _and you haven't done it yourself_, the cause is one of two things:

1. Sonarr/Radarr are not importing downloaded media
2. Cloudplow isn't uploading things to the cloud.

If you are using rclone’s `--vfs-cache=full`, then there’s a third likely cause:

3. Your rclone vfs cache is filling your disk

This is written assuming Usenet downloads, so filling your disks with seeding torrents isn't covered.  You can use these tools to find out if that's the issue, though.

## Where is the space going?

The first step is to find out where the space is going on your disk; which directories contain all the files.

At a command prompt, type:

```
sudo ncdu -x --exclude /opt/plex /
```
What’s that command?

sudo	run with root privileges
ncdu	show graphic display of disk usage
-x	don’t cross filesystem boundaries [this will show only local space used and won't cross over to remote file systems like your google drive]
--exclude /opt/plex	ignore this directory; it’s full of thousands of tiny files that take forever to scan and MOST LIKELY you’re not going to want to delete anything from here. 
/	starting point of scan

You'll probably see something like this:

ncdu 1.12 ~ Use the arrow keys to navigate, press ? for help
--- / ------------------------------------------------------
  558.0 GiB [##########] /mnt
   20.9 GiB [          ] /var
    3.5 GiB [          ] /usr

Drill into /mnt/local:

ncdu 1.12 ~ Use the arrow keys to navigate, press ? for help
--- /mnt/local ---------------------------------------------
                         /..
  472.9 GiB [##########] /downloads
   43.9 GiB [          ] /Media
   37.5 GiB [          ] /Backups
    3.7 GiB [          ] /transcodes

Here, I have 473 GB of unimported downloads and 44 GB waiting to be uploaded by Cloudplow.

Rclone vfs cache is more install-dependent.  I’m going to assume that if you’re reading this you didn’t change things from the defaults, and chances are you’ll see something like this:

ncdu 1.12 ~ Use the arrow keys to navigate, press ? for help ------------------------------------------------------------
  252.3 GiB [##########] /home
  119.6 GiB [####      ] /mnt
   29.5 GiB [#         ] /var
    3.4 GiB [          ] /usr

Drill into /home/YOUR_USERNAME/:

ncdu 1.12 ~ Use the arrow keys to navigate, press ? for help
--- /home/seed ---------------------------------------------
                         /..
  203.0 GiB [##########] /.cache
   37.9 MiB [          ] /.pkg-cache
   34.5 MiB [          ] /.npm

And further into .cache/rclone:

ncdu 1.12 ~ Use the arrow keys to navigate, press ? for help
--- /home/seed/.cache/rclone -------------------------------
                         /..
  202.9 GiB [##########] /vfs
    4.8 MiB [          ] /vfsMeta
   16.0 KiB [          ] /webgui

That’s your VFS cache.


***
