
1. Go into the Cloudbox folder

    ```bash
    cd ~/cloudbox
    ```

1. To start the install, run the following command:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags mediabox
   ```

1. When asked for a Plex Claim Token (_not the same as a Plex login token - a Plex Claim Token starts with `CLAIM_`_), go to https://plex.tv/claim, login to your Plex account if required, copy the claim token, and paste it at the prompt. When you paste it, you will see nothing; this is normal. Just press enter to continue.

   _Note: If you make a mistake here, see the [[FAQ|FAQ#if-you-are-unable-to-find-your-plex-server]]._

    ![Plex Claim Token Prompt](http://i.imgur.com/SkRnay2.png)

    ![Plex Claim Token](https://i.imgur.com/HZJ2Oqo.png)

1. The next screen will show you what claim token was submitted (it will be shown in lowercase) and will continue with the rest of the Mediabox install.

    ![Plex Claim Token Shown](http://i.imgur.com/ubnNg3I.png)


1. Reboot after install completes (this is important):

    ```bash
    sudo reboot
     ```

1. If you do not see your Plex server after logging in (perhaps because the claim token was entered, incorrectly), see [[FAQ|FAQ#if-you-are-unable-to-find-your-plex-server]].
