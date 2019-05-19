
- `user`: User account for the server. 

   - If user account with this name does not already exist, it will be created during install. 

   - Default is `seed`. 

   - This parameter is **required**.

- `passwd`: Password for the user account and for misc apps. 

  - This parameter is **required**.

  - This password will be used to setup NZBGet, ruTorrent, NZBHydra2, and other apps.

- `domain`: Domain name for the Cloudbox server. 

   - If you don't have one, see [[here|Prerequisites: Domain Name]].

- `email`: E-mail address. 

  - This parameter is **required**.

  - This will be used to 1) Register the Let's Encrypt SSL certificates, and 2) Receive certificate expiration notices.

  - This will also be used for [[Cloudflare authentication|Prerequisites: Cloudflare]] (i.e. this must match the e-mail address used in the Cloudflare account profile).

- `cloudflare_api_token`: [[Cloudflare API Token|Prerequisites: Cloudflare]]. 


   - Fill this in to have Cloudbox add subdomains on Cloudflare, automatically; leave it blank, to have all Cloudflare related functions disabled. 

   - This parameter is optional. 

   - Default is blank.

   - Note: CDN (i.e. proxy) will not be turned on, by default, but you may turn them on later (see [[here|Prerequisites: Cloudflare#post-setup]]).

- `plex`: Plex Credentials. 

   - This will be used to 1) claim the Plex server under your username, and 2) generate Plex Access Tokens for apps such as Plex Autoscan, etc. 

  - This parameter is optional. 

  - `user` - Plex username or email address on the profile.

  - `pass` - Plex password.

- `pushover`: Pushover settings. 

  - This will be used to send out messages during certain tasks (e.g. backup). 

  - This parameter is optional. 

  - `app_token` - Pushover Application API Token (create a new application for Cloudbox). 

  - `user_key` - Pushover User Key. 

  - `priority` - Priority level for messages. 

    - Choices are: `-2`, `-1`, `0`, `1`, and `2`. 

    - Default is blank (i.e. `0`).