# Getting a Server

You will need a dedicated server, from a server provider (e.g. Hetzner, kimsufi, OVH, etc), installed with Ubuntu Server [16.04](http://releases.ubuntu.com/16.04/) or [18.04](http://releases.ubuntu.com/18.04/).




_Note 1: Cloudbox only supports x64 (i.e. Intel or AMD 64) machines. ARM based hardware is not supported._

_Note 2: If you are using a Scaleway server, read [[this|FAQ#if-you-are-using-a-scaleway-server]]._

_Note 3: If you are setting this up on a home server, make sure you open the relevant [[ports|Reference: Cloudbox Ports]] (eg `80`, `443`, etc) in your [router](https://portforward.com/router.htm)/firewall, before installing Cloudbox._

_Note 4: If using Ubuntu Desktop, make sure SSH is enabled._

_Note 5: Do not install Ubuntu 18.10 as there is currently no Docker release out for it. See [here](https://github.com/docker/for-linux/issues/442)._

# Tips

## Ubuntu

### 16.04

- If given an option like below, choose the one with the `HWE Kernel`. 

     ![](https://i.imgur.com/nBCsD9E.png)

- If you get an option like below, select choose `ubuntu-1604-xenial-64-minimal`.

  ![](https://i.imgur.com/DcZAAWM.png)


### 18.04

- If you get an option like below, select choose `ubuntu-1804-beaver-64-minimal`.

  ![](https://i.imgur.com/DcZAAWM.png)

## Partitioning:
- If you have multiple hard drives on the server (eg. 2 x 4 TB), put them in RAID 0 to maximize space and speed (you don't need redundancy as you can schedule backups of Cloudbox).

- Set all available space to `/` (remove `/home` and `/data` partitions).

- Leave ample space in `/boot` (e.g. 2+ GB).

- Examples

   - Online.net

     ![](https://i.imgur.com/1rDCs4z.png)

   - OVH

     ![](https://i.imgur.com/GRTjQvt.png)

     ![](https://i.imgur.com/UqR2GCv.png)
