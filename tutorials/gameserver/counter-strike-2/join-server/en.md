---
slug: "join-server"
language: "en"
title: "How to Join Your Counter-Strike 2 Server"
description: "Join a Counter-Strike 2 server"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 7
related: ["gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/configure-server", "gameserver/counter-strike-2/create-backup", "gameserver/counter-strike-2/kick-ban-players"]
---

## Find connection details

> [!NOTE]
> You can find the IP address and port of your server in the **dashboard** of your server under the overview. If a password is set in the **Server password** field in the **Config Editor**, you will be asked for it when joining.

## Via Steam server browser

1. **Open Steam**\
   Open the Steam client.

2. **Open server browser**\
   Click on **View** in the top left and select **Game Servers**.

3. **Add server**\
   Click on the **Favorites** tab and then on **+** at the bottom right.

4. **Enter server address**\
   Enter the IP address and port of your server.

   > [!TIP]
   > **Example**
   >
   > ```text
   > 169.254.169.254:27015
   > ```

5. **Connect**\
   Select the server and click **Connect**.

## Search by server name

1. **Open Steam**\
   Open the Steam client.

2. **Open server browser**\
   Click on **View** in the top left and select **Game Servers**.

3. **Open Internet tab**\
   Select the **Internet** tab and use the filter to search for the name of your server.

   > [!NOTE]
   > Your server only shows up in the public server list if you have entered a token in the **Steam server token** field in the **Config Editor**, see [Configure Server](/tutorials/gameserver/counter-strike-2/configure-server).

4. **Join the server**\
   Select your server from the list and click **Connect**.

## Via game console

1. **Start CS2**\
   Launch Counter-Strike 2.

2. **Open console**\
   Press `~` to open the console.

   > [!NOTE]
   > If the console does not open, enable it under **Settings → Game → Enable Developer Console**.

3. **Connect**\
   Enter the following command:

   ```text
   connect IP:Port
   ```

   > [!TIP]
   > **Example**
   >
   > ```text
   > connect 169.254.169.254:27015
   > ```
