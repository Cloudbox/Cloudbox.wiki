Cloudbox makes setting up your domain a breeze by automating DNS settings via Cloudflare.

Although, Cloudflare is not required for Cloudbox, we still recommend it because  1) It's free account, and 2) The DNS updates are near instant. We especially recommend it if you plan on setting up a Plex/Feeder box setup. 

_Note: Cloudbox does not enable CDN/Proxy by default, but you may do so on your own after it Cloubox sets up your DNS settings._

The steps below will take you through setting up your Cloudflare account.

## Signing-Up

1. Sign up for a free [Cloudflare](https://www.cloudflare.com/) account. 

1. On your Domain Registrar's website (e.g. GoDaddy, Namecheap, etc), set the Name Servers to what Cloudflare instructs you to.

   - Examples:
     
     - Namecheap.com -> "Dashboard" -> _your domain.ltd_ -> "Manage" -> "Name Servers" -> "Custom DNS" -> add the nameservers in.

       ![](https://i.imgur.com/K4OI1XD.png)

     - Namesilo.com -> "Manage My Domains" -> _your domain.ltd_ -> "NameServers" -> "Change" ->  add the nameservers in.

       ![](https://i.imgur.com/a7DMp0I.png)

## Setup

1. Go to [Cloudflare.com](https://www.cloudflare.com/). 

1. Your domain will have "Active" status. 

   ![](https://i.imgur.com/p1hAy3a.png) 

1. Click on your domain to continue. 

1. Click the "Crypto" tab and set "SSL" to `Full (strict)`.

   ![](https://i.imgur.com/ph1pNZx.png)

   1. Under the "DNS" tab, add the A records for all your [[subdomains | Basics: Accessing Cloudbox Apps#default apps]], with the IP address pointing to your server. Set the `plex` subdomain to `DNS and HTTP proxy (CDN)` (click the cloud icon). The others can be left as `DNS Only`, or  `DNS and HTTP proxy (CDN)` if you wish.

      _Note 1: If you have a separate Plex and Feeder setup, you will need to create A Records for both IP addresses (Plex and Feeder boxes) and set them to their respective subdomains._

      _Note 2: From now on, any DNS settings changes and/or adding of subdomains will now be done on Cloudflare instead of your Domain Registrar's website._



      ![](https://i.imgur.com/YxEFms3.png)
   


## Post-Setup

After Cloudbox has added in the subdomains, you may go back in and turn on CDN for for them.

_Note: Leave the subdomains `plexbox` and `feederbox` as "DNS Only", as that is used to reach your servers directly._

You can do this by:

1. Clicking the "DNS" tab.

1. Find the subdomain of interest.

1. Under "Status", click the gray cloud icon ("DNS Only") to switch to an orange one ("DNS and HTTP proxy (CDN)").

   ![](https://i.imgur.com/3ni5DMr.png)

   ![](https://i.imgur.com/vKlKOSL.png)




