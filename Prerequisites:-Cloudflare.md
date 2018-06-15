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

1. Your domain will have an "Active" status. 

   ![](https://i.imgur.com/p1hAy3a.png) 

1. Click on your domain to continue. 

1. Click the "Crypto" tab and set "SSL" to `Full (strict)`.

   ![](https://i.imgur.com/PeWGHfP.png)


## Cloudflare API Key

1. Go to [Cloudflare.com](https://www.cloudflare.com/). 

1. Click the "Overview" tab, click "Get your API key",  

   ![](https://i.imgur.com/bQiRBc9.png)

1. Under "API Keys", and then "Global API Key", click "View".

   ![](https://i.imgur.com/pCmp5dp.png)

1. On the login popup, type in your password and click "View". 

   ![](https://i.imgur.com/gTLXDH2.png)

1. Save your API key as this will be used later in during [install](First-Time-Install%3A-Configuring-Settings). 

   ![](https://i.imgur.com/ET91JKG.png)

## Post-Setup

After Cloudbox has added in the subdomains, you may go back in and turn on CDN for for them.

_Note: Leave the subdomains `plexbox` and `feederbox` as "DNS Only", as that is used to reach your servers directly._

You can do this by:

1. Going to [Cloudflare.com](https://www.cloudflare.com/). 

1. Clicking the "DNS" tab.

1. Find the subdomain of interest.

1. Under "Status", click the gray cloud icon ("DNS Only") to switch to an orange one ("DNS and HTTP proxy (CDN)").

   ![](https://i.imgur.com/vKlKOSL.png)




