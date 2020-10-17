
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
#### IMPORTANT: Enter a password for the user.  Don't leave it blank. Even if you are planning to use SSH keys to connect to your box.  This user and password are used to set up authentication for some applications in this repo and Community, and a blank password may cause trouble there. ####
#### IMPORTANT: This is a YAML file, and values you can enter here are subject to YAML file format rules.  Most notably, there are a variety of characters that CANNOT be the first character of an unquoted string, like all the strings in the default version of this file.  For the most part, these will be caught and you will be alerted at the beginning of the install process.  THERE IS A NOTABLE EXCEPTION.  If you start your username or password with a `#`, it will be considered a comment and the install script will never see it.  You will instead get an error later complaining that a user value is blank. If you really really want to use a special character as the first character in your username or password, wrap the string in quotes. ####
#### NOTE: Formatting [notably spacing] is significant in this file.  There needs to be a space between `key:` and `value` as shown above. Leaving the space out will result in parsing errors that may present in unclear ways, even though the file may pass YAML validation. Missing spaces in YAML config files is a routine source of support issues. ####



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


