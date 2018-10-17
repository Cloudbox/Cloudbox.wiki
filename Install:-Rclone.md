[Rclone](https://rclone.org) (by Nick Craig-Wood) is "rsync for the cloud". Basically, it is used to transfer data to or from a variety of supported cloud storage providers (eg Google Drive).

Rclone is used by [[Cloudplow]] and [[Backup|Cloudbox Backup and Restore]] to upload media and backup Cloudbox, respectively.

The guide below assumes you are using Google Drive. 

If you already have an Rclone remote pointed to Google Drive with the remote name `google`, you may skip this page. If it is named differently, you can edit your Rclone config file and rename the remote to `google` (see [[below|Install: Rclone#existing-rclone-setup]]). 


## New Rclone Setup

1. Run the following command:

   ```
   rclone config
   ```

1. Type `n` for "New remote" and press enter. 

   ![](https://i.imgur.com/vYZn9Sb.png)

1. For "name", type in `google` and press enter.

   ![](https://i.imgur.com/7N97EGa.png)

1. For "Type of storage", type in `drive`, or the corresponding number, and press enter.

   ![](https://i.imgur.com/ykmdjKb.png)

1. Create a [[Google Drive API Client ID and Client Secret]] for Rclone.

1. `Client ID`:

   `Client ID` from Step 5.

1. `Client Secret`:

   `Client Secret` from Step 5.

1. (New for Rclone 1.40) `Scope that rclone should use when requesting access from drive:`

   ```
   drive
   ```
   (Full access all files, excluding Application Data Folder)

   _Note: You can also type in the number for the option._

1. (New for Rclone 1.40) `ID of the root folder`:

   Leave blank and press `enter`.

1. (New for Rclone 1.40) `Service Account Credentials JSON file path:`

   Leave blank and press `enter`.

1. `Use auto config?`

   ```
   n
   ```

   (you are working on a remote or headless machine)

1. `If your browser doesn't open automatically go to the following link:`

   - Copy the link the screen shows and paste it in your browser on the host computer.

   - If asked, login with your Google account and click `Allow`.

      - _Note: You must use the same Google account as the Google Drive one you intend to use (see [[Prerequisites|Prerequisites: Cloud Storage]])._

   - Copy the `verification code`.


1. `Enter verification code>`

   Paste the `verification code` from above.

1. `Configure this as a team drive?`

   ```
   n
   ```
   (no)

1. Confirm Remote is OK:

   ```
   y
   ```
   (Yes this is OK)

1. `Rclone Config Menu:`

   ```
   q
   ```
   (Quit config)



## Existing Rclone Setup 

If Rclone is already setup with Google Drive, you will need to rename the Google Drive remote to `google` (if it isn't already):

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
