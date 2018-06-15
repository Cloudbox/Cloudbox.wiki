You will need a paid domain name as Cloudbox apps are accessed via https://appname._yourdomain.com_ (see [[Basics: Accessing Cloudbox Apps]]).
 	 
_Note: Free domain name providers, such as Freenom, do not support wildcard DNS settings, and paid domain names can be had for less than a dollar per year (see promo deals on various sites)._

## Setup:

1. Get a domain name from any domain name registry (e.g. Namecheap.com, Godaddy.com, Namesilo.com, etc).

2. Created an A Record for your subdomains with `*` for host and set the value to your server IP address.

   | **Type** | **Host** | **Value**                | **TTL**   |
   | -------- |:-------- | ------------------------ |:--------- |
   | A Record | *        | _Your server IP address_ | Automatic |

   **Plex/Feeder Box Users:** You will need to create A Records for both IP addresses (Plex and Feeder box) and set them to their respective subdomains.

## Examples: 


### Namecheap 

Domain List > Manage > Advanced DNS > Add New Record > A Record > `*` for Host > Server IP for Value.

   ![](http://i.imgur.com/I7h5jSs.png)

