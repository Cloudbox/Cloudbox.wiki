You will need a paid domain name as Cloudbox apps are accessed via https://appname._yourdomain.com_ (see [[Basics: Accessing Cloudbox Apps]]).
 	 
-_Note: Free domain name providers, such as Freenom, do not support wildcard DNS settings. Also paid domain names can be had for less than a dollar (see promo deals on various sites)._	+_Note: Free domain name providers, such as Freenom, do not support wildcard DNS settings. Also, paid domain name are not that expensive; some can be had for less than a dollar per year (see promo deals on various sites)._

**Setup:**

1. Get a domain name from any domain name registry (e.g. Namecheap.com, Godaddy.com, Namesilo.com, etc).

2. Created an A Record for your subdomains with `*` for host and set the value to your server IP address.

   | **Type** | **Host** | **Value**                | **TTL**   |
   | -------- |:-------- | ------------------------ |:--------- |
   | A Record | *        | _Your server IP address_ | Automatic |

   _Note 1: Make sure there is also an A Record for the bare domain (e.g. `@` for host). This should be there by default. If not, then add it in._


   _Note 3: If you have a separate Plex and Feeder setup, you will need to create A Records for both IP addresses (Plex and Feeder boxes) and set them to their respective subdomains._


   Example: For Namecheap.com, go to Domain List > Manage > Advanced DNS > Add New Record > A Record > `*` for Host > Server IP for Value.

   ![](http://i.imgur.com/I7h5jSs.png)


4. Save Changes.
