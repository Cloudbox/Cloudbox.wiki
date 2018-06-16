You will need a paid domain name as Cloudbox apps are accessed via https://appname._yourdomain.com_ (see [[Basics: Accessing Cloudbox Apps]]).
 	 
_Note: Free domain name providers, such as Freenom, do not support wildcard DNS settings, and paid domain names can be had for less than a dollar per year (see promo deals on various sites)._

## Basic Setup

1. Get a domain name from any domain name registry (e.g. [Namecheap](https://Namecheap.com), [Godaddy](https://Godaddy.com), [Namesilo](https://Namesilo.com), etc).

2. Created an A Record for your subdomains with `*` for host and set the value to your server IP address.

   | **Type** | **Host** | **Value**           | **TTL**   |
   |:-------- |:-------- |:------------------- |:--------- |
   | A Record | *        | _Server IP Address_ | Automatic |

## Plex/Feeder Box Setup 

- For non Cloudflare users, you will need to create A Records for both IP addresses (Plex and Feeder box) and set them to their respective subdomains. 

  | **Type** | **Host**     | **Value**               | **TTL**   |
  |:-------- |:------------ |:----------------------- |:--------- |
  | A Record | plex         | _Media Box IP Address_  | Automatic |
  | A Record | plexpy       | _Media Box IP Address_  | Automatic |
  | A Record | plexrequests | _Media Box IP Address_  | Automatic |
  | A Record | jackett      | _Feeder Box IP Address_ | Automatic |
  | A Record | nzbhydra2    | _Feeder Box IP Address_ | Automatic |
  | A Record | radarr       | _Feeder Box IP Address_ | Automatic |
  | A Record | sonarr       | _Feeder Box IP Address_ | Automatic |
  | A Record | rutorrent    | _Feeder Box IP Address_ | Automatic |
  | A Record | nzbget       | _Feeder Box IP Address_ | Automatic |
  | A Record | organizr     | _Feeder Box IP Address_ | Automatic |
  | A Record | portainer    | _Feeder Box IP Address_ | Automatic |


- For Cloudflare users, you can leave a single A Record with a wilcard, like the table in [Basic Setup](#basic-setup). 

## Example(s)


### Namecheap 

Domain List > Manage > Advanced DNS > Add New Record > A Record > `*` for Host > Server IP for Value.

   ![](http://i.imgur.com/I7h5jSs.png)

