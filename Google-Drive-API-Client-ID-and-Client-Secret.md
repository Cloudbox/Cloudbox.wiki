The following guide will show you how to get a Google Drive API Client ID and Client Secret.

This guide is assuming you are using a standard GSuite Business or GSuite Workspace account.  Some of the things shown here don't show up or work on a POGA [Plain Old Google Account].  There are workarounds, but they are not documented here as the primary reason one would use them would be to utilize a Shared Drive from an account you don't control, which is Not Recommended.

1. Open Google APIs Console site: https://console.developers.google.com and login with your Google account.

   If this is your first time here, click "CREATE PROJECT".  If you have projects defined already, create a new one as you have before.

    ![](https://i.ibb.co/Q9ShVQQ/Google-01.png)

   Note: It is probably better to create a separate project for each app you plan to use (e.g. Rclone, etc). 

1. Name the project (e.g. Rclone). Click "Create".

    ![](https://i.ibb.co/VJSjZTq/Google-02-New-Project.png)

1. Click "ENABLE APIS AND SERVICES" at the top.

    ![](https://i.ibb.co/kGvYbsw/Google-03.png)

1. Search for "Drive". Click "Google Drive API".

    ![](https://i.ibb.co/Z1W5095/Google-05.png)

1. On following screen, click "ENABLE" to enable Google Drive API.

    ![](https://i.ibb.co/9qnGX2G/Google-06.png)

1. Now click "Credentials" in the left column, then  "Configure consent screen" over on the right.

    ![](https://i.ibb.co/7YRw0Rc/Google-07.png)
    ![](https://i.ibb.co/cDYRb9Q/Google-08.png)

1. On this screen, select "Internal", and click "Create".

    ![](https://i.ibb.co/wct548w/Google-09.png)

1. On this screen:
    1. type in the App Name (e.g. Rclone)
    1. Enter a "User support email"
    1. Scroll to the bottom
    1. Enter an email address under "Developer contact information"
    1. Click "SAVE AND CONTINUE".

    ![](https://i.ibb.co/PFR5HzL/Google-10a-Consent.png)
    ![](https://i.ibb.co/4m6yGB6/Google-10b-Consent.png)

1. Click on "Credentials" in the sidebar, then "Create credentials". Select "OAuth Client ID" in the drop down list.

    ![](https://i.ibb.co/4fTkDWb/Google-11.png)

13. For "Application Type", select "Desktop App", type in any name, and click "Create".

    ![](https://i.ibb.co/7gSP0jK/Google-12.png)

14. You will now be presented with the "client ID" and "client secret".

    ![](https://i.ibb.co/KmdBJVQ/Google-13.png)
