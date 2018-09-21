
**Note:** Having `{{user}}` in the path tells Ansible to fill in the username automatically. You do not need to fill in your actual username.

---

- `user`: User account for the server. If user account with this name does not already exist, it will be created during install. Default is `seed`. This parameter is required.

- `passwd`: Password for the user account. This parameter is required.

  - Note: This password is also used for NZBGet, ruTorrent, and NZBHydra2.

- `domain`: Domain name for the Cloudbox server. If you don't have one, see [[here|Prerequisites: Domain Name]].

- `email`: E-mail address. This parameter is required.

  - This will be used to 1) Register the Let's Encrypt SSL certificates, and 2) Receive certificate expiration notices.

  - This will also be used for [[Cloudflare authentication|Prerequisites: Cloudflare]] (i.e. this must match the e-mail address used in the Cloudflare account profile).

- `cloudflare_api_token`: [[Cloudflare API Token|Prerequisites: Cloudflare]]. Fill this in to have Cloudbox add subdomains on Cloudflare, automatically; leave it blank, to have all Cloudflare related functions disabled. This parameter is optional. Default is blank.

   - Note: CDN (i.e. proxy) will not be turned on, by default, but you may turn them on later (see [[here|Prerequisites: Cloudflare#post-setup]]).

- `plex`: Plex Credentials. This parameter is optional. 

  - This will be used to 1) claim the Plex server under your username, and 2) generate Plex Access tokens for apps such as Plex Autoscan, etc.

  - `user` - Plex username or email address on the profile.

  - `pass` - Plex password.

- `pushover`: Pushover credentials and settings. This parameter is optional. 

  - This will be used to send out messages during certain tasks (e.g. backup). 

  - `app_token` - Token from the App that will be created for Cloudbox. 

  - `user_key` - User key for Pushover. 

  - `priority` - Priority Level of pushover messages. Choices are: `-2`, `-1`, `0`, `1`, `2`. Default is blank (`0`).