
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:1 -->

1. [Introduction](#1-introduction)
2. [URL](#2-url)
3. [Initial Setup](#3-initial-setup)
	1. [Domain](#i-domain)
	2. [Install](#ii-install)
	3. [Login](#iii-login)
4. [Setup Wizard](#4-setup-wizard)
	1. [Adding Items](#i-adding-items)
	2. [Organizing](#ii-organizing)
	3. [Tags](#iii-tags)
	4. [Settings](#iv-settings)
5. [Supported Applications](#5-supported-applications)

<!-- /TOC -->

# 1. Introduction

[Emby](https://emby.media) is a media server designed to organize, play, and stream audio and video to a variety of devices

![](https://i.imgur.com/P3TkSfV.jpg)

# 2. URL

 - To access Emby, visit https://emby._yourdomain.com_

# 3. Initial Setup

## i. Domain

- See [[Adding a Subdomain|Adding a Subdomain]] on how to add the subdomain `emby` to your DNS provider.

- _Note: You can skip this step if you are using [[Cloudflare|Prerequisites: Cloudflare]] with Cloudbox._

## ii. Install

  - Run the following commands:

    ```bash
    cd ~/cloudbox/
    ```

    ```bash
    sudo ansible-playbook cloudbox.yml --tags emby  
    ```

# 4. Setup Wizard

1. Visit https://emby._yourdomain.com_.


1. **Select** your preferred display language and click **Next**.

   ![](https://i.imgur.com/mbRLNED.png)

1. **Type** in your name in the first field and **type** in your Emby connect username in the second one. If you haven't already signed up for Emby connect, please visit https://emby.media/connect to do so. 

   ![](https://i.imgur.com/IdAHjqP.png)

1. Confirm the message by clicking **Got It**.

   ![](https://i.imgur.com/RvXgVck.png)

1. **Confirm** the link in your email. 

   ![](https://i.imgur.com/Ah8LCBQ.png)

   ![](https://i.imgur.com/8kB6UVI.png)

1. Skip the adding of the libraries and click **Next**.

   ![](https://i.imgur.com/76WN7KQ.png)

1. Select your preferred metadata language and Country (_`English` and `United States` are recommended_) and click **Next**.

   ![](https://i.imgur.com/YPFIbfH.png)


1. Uncheck **Enable automatic port mapping** and click **Next**.

   ![](https://i.imgur.com/fD1AknT.png)

1. **Check** to accept the terms and click **Next**.

   ![](https://i.imgur.com/KEhZYFa.png)

1. Click **Finish**.

   ![](https://i.imgur.com/ZJ1m6dZ.png)

1. You will now be taken to the **Dashboard** view.


<!-- ### 5. Settings -->
# 5. Settings

## i. Add Media Libraries

In this section, we will add two libraries: one for Movies and one for TV Shows.

### Add the Movie Library

1. Go to **Library** and click **Add Media Library**.

   ![](https://i.imgur.com/Reixrpp.png)

1. Under **Content type**, select **Movies**. 

   ![](https://i.imgur.com/Afwb8oH.png)

   ![](https://i.imgur.com/MUqjrm5.png)

1. Click **+** next to **Folders**.

1. **Select** `/data` and then `/Movies`, or you can also just **type** in `/data/Movies`. Click **OK**.

   _Note: These [[paths|Basics: Cloudbox Paths]] are for the standard library setup. If you have [[customized|Customizing-Plex-Libraries]] it, use those paths instead._

   ![](https://i.imgur.com/UiXspBL.png)

1. Click **OK** once more.

  ![](https://i.imgur.com/gjOtiSy.png)

### Add the TV Shows Library


1. Go to **Library** and click **Add Media Library**.

   ![](https://i.imgur.com/Reixrpp.png)

1. Under **Content type**, select **TV shows**. 

   ![](https://i.imgur.com/Afwb8oH.png)

   ![](https://i.imgur.com/ThVUSyI.png)

1. Click **+** next to **Folders**.

1. **Select** `/data` and then `/TV`, or you can also just **type** in `/data/TV`. Click **OK**.

   _Note: These [[paths|Basics: Cloudbox Paths]] are for the standard library setup. If you have [[customized|Customizing-Plex-Libraries]] it, use those paths instead._

   ![](https://i.imgur.com/shR8IZB.png)

1. Click **OK** once more.

  ![](https://i.imgur.com/gI0jAIq.png)



# Create an API Key

  1. Click the **Settings** icon.

     ![](https://i.imgur.com/ooc9sCL.png)

  1. Under **Expert**, click **Advanced**.

     ![](https://i.imgur.com/dslwDdM.png)
 
  1. Click the **Security** tab at the top. 

     ![](https://i.imgur.com/Zd1XW28.png)

  1. Under **Api Keys** click **+**. 

     ![](https://i.imgur.com/hcmabil.png)

  1. Fill in an **App name** (e.g. Ombi) and click **OK**.

     ![](https://i.imgur.com/CSonhIf.png)

  1. And now have your **Api Key**.

     ![](https://i.imgur.com/Ixi686z.png)