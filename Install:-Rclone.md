[Rclone](https://rclone.org) (by Nick Craig-Wood) is "rsync for the cloud". Basically, it is used to transfer data to or from a variety of supported cloud storage providers (eg Google Drive).

Rclone is used by [[Cloudplow]] and [[Backup|Cloudbox Backup and Restore]] to upload media and backup Cloudbox, respectively.

The guide below assumes you are using Google Drive. 

If you would like to set this up with another cloud storage provider, but have not setup Rclone yet, then follow the guide [[below|Install: Rclone#new-rclone-setup]] and replace all mentions of "Google Drive" with your preferred cloud storage provider's name. [Note that this does not mean that any arbitrary rclone backend will actually work in this context]

If you already have Rclone configured, you can jump directly to the [[relevant section|Install: Rclone#existing-rclone-setup]]. 

## New Rclone Setup

This guide goes through configuring rclone to connect to a Google Drive "My Drive".  You can substitute a Shared Drive ["Shared Drives" and "Team Drives" are the same thing] if you are familiar with that process.  Currently, that isn't documented here.

Before you start, you should install the current version of rclone on your local computer.  You will need it to authenticate the rclone remote due to changes on the Google side.

1. Run the following command:

   ```
   rclone config
   ```

1. Type `n` for "New remote" and press <kbd class="platform-all">Enter</kbd>. 

   ![](https://i.imgur.com/vYZn9Sb.png)

1. For "name", type in `google` and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/7N97EGa.png)

1. For "Type of storage", type in `drive`, or the corresponding number, and press <kbd class="platform-all">Enter</kbd>.  Note that this list is constantly changing, will be much longer, and the numbers won't match what's shown here.  **Read what's on the screen.**

   ![](https://i.imgur.com/CPuWt5u.png)

1. Create a [[Google Drive API Client ID and Client Secret]] for Rclone.

   (If you know what you're doing and want to use a service account file to authenticate, you can skip creating the ID and Secret and leave the next two items blank)

1. For "Google Application Client ID", paste the Client ID from Step #5, and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/59dHZqb.png)

1. For "Google Application Client Secret", paste the Client Secret from Step #5, and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/SqSsa8z.png)

1. For the "Scope that rclone should use when requesting access from drive", type in `drive`, or the corresponding number (i.e. `1`), to select "Full access all files, excluding Application Data Folder", and press <kbd class="platform-all">Enter</kbd>. 

   ![](https://i.imgur.com/P6o3cNz.png)

1. For "ID of the root folder", leave blank and press <kbd class="platform-all">Enter</kbd>. 

   ![](https://i.imgur.com/Bdsb6BM.png)

1. For "Service Account Credentials JSON file path", leave blank and press <kbd class="platform-all">Enter</kbd>.

   (If you know what you're doing and want to use a service account file to authenticate, enter the path to the service account JSON file here)

   ![](https://i.imgur.com/eaXumNJ.png)

1. For "Edit advanced config", type `n` and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/kxH6x1N.png)

1. For "Use auto config?", type `n` for "...remote or headless machine" and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/EbYDWTT.png)

1. In the next section, follow the instructions as shown. 

   ```
   For this to work, you will need rclone available on a machine that has  a web browser available.
   For more help and alternate methods see: https://rclone.org/remote_setup/
   Execute the following on the machine with the web browser (same rclone version recommended):
       rclone authorize "drive" "xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
   Then paste the result.
   Enter a value.
   config_token>
   ```

1. If asked to login, use the Google Drive account you want to store your data in (see [[Prerequisites|Prerequisites: Cloud Storage]]). 

   ![](https://i.imgur.com/fTrfnTD.png)

1. Give access by clicking "Allow".

   ![](https://i.imgur.com/SCYqFgL.png)

1. The browser should report success.

   ![image](https://user-images.githubusercontent.com/3865541/167507914-5968250c-a862-49d7-a17a-6a1664b3d0cf.png)

1. And a token should show up in the terminal on your local computer:

   ```
   2022/05/09 22:56:09 NOTICE: Log in and authorize rclone for access
   2022/05/09 22:56:09 NOTICE: Waiting for code...
   2022/05/09 22:56:16 NOTICE: Got code
   Paste the following into your remote machine --->
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ...
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   <---End paste
   ```

1. Paste the token at the rclone prompt and press <kbd class="platform-all">Enter</kbd>.

   ```
   Enter a value.
   config_token>  PASTE_YOUR_TOKEN_HERE
   ```

1. For "Configure this as a team drive?", type `n` and press <kbd class="platform-all">Enter</kbd>.

   NOTE: This guide is documenting the standard case, which does not use Shared Drives.  If you are familiar with setting up Shared Drives, you can do so here.

   ![](https://i.imgur.com/b7dfkIC.png)

1. To confirm that the remote details look OK, type `y` and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/igpNDKb.png)

1. To exit, type `q` and press <kbd class="platform-all">Enter</kbd>.

   ![](https://i.imgur.com/h9lbQDn.png)



## Existing Rclone Setup 

The default remote specified in [[settings.yml|Install: settings.yml]] is `google` for Google Drive. If the Rclone remote in your config has the same name, then you are OK to skip this page and go on to the next. 

If you are using Google Drive and the Rclone remote in your config has a different name, then you will need to either:

- Rename your current Rclone remote to the default one (i.e. `google`). Instructions for this are below. 

  Or

- Edit the Rclone remote entry in [[settings.yml|Install: settings.yml]] with yours.

If you prefer to use another cloud storage provider, you can add the name of the Rclone remote in to [[settings.yml|Install: settings.yml]].

### Rename Existing Rclone Remote

To rename the Google Drive remote to `google`:

1. Find and edit your Rclone configuration file.

   ```
   nano $(rclone config file | tail -n 1)
   ```
1. Rename the Google Drive drive remote (name between the brackets) to `google`.

1. It will now look like this:

   ```
   [google]
   type = drive
   client_id = 1234567890123-mjffsmxvendscftuvnyngkhegapovgnv.apps.googleusercontent.com
   client_secret = klflzftkrwuwuedesxzewsfz
   token = {"access_token":"ya30.gelftvrymioiilvdtfegfvhfgallrhocewjckdnnvmxdjpjzbdhkmgulvqhgbafkdtpottzthhnyzysxwlpf-38ikRIxZvimyoxyKdse$
   ```
1. Save the file and exit: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.

1. Copy the config file to `~/.config/rclone/rclone.conf` (if it isn't there already):

   ```
   cp -n $(rclone config file | tail -n 1) ~/.config/rclone/rclone.conf
   ```

1. Give it the proper ownership and permissions. Replace `user` and `group` to match yours' (see [here](FAQ#find-your-user-id-uid-and-group-id-gid)):

   ```
   sudo chown user:group ~/.config/rclone/rclone.conf
   sudo chmod 755 ~/.config/rclone/rclone.conf
   ```
