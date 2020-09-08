
##  Overview of accounts.yml ##


```yaml
---
user:
  name: seed
  pass: password123
  domain: testcloudbox.ml
  email: your@email.com
cloudflare:
  email:
  api:
plex:
  user:
  pass:
pushover:
  app_token:
  user_key:
  priority:
```
## Editing accounts.yml ##

#### NOTE: The user defined in this file should NOT be `root`. ####
#### NOTE: You will need to edit everything shown above to reflect your domain, email, user, and password. ####
#### NOTE: Formatting [notably spacing] is significant in this file.  There needs to be a space between `key:` and `value` as shown above. Leaving the space out will result in parsing errors that may present in unclear ways, even though the file may pass YAML validation. Missing spaces in YAML config files is a routine source of problems on the Discord. ####



1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Open the file for editing:

   - For encrypted `accounts.yml`:

     ```bash
     ansible-vault edit accounts.yml
     ```

   - For plain text `accounts.yml`:

     ```bash
     nano accounts.yml
     ```

1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.


##  Options in accounts.yml

Choose one of the following:

- [[HTML Page|https://htmlpreview.github.io/?https://github.com/Cloudbox/cloudbox.github.io-backup/blob/master/wiki/accounts_yml.html]] (better format)
- [[Wiki Page|Options in accounts.yml]]


