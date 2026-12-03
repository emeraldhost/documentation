---
slug: "upload-world"
language: "en"
title: "How to Upload a World to Your Minecraft Bedrock Edition Server"
description: "Step-by-step instructions on how to upload a world to your Minecraft Bedrock Edition server."
tags: []
date: "2025-08-26"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Upload World"
sort: 17
related: ["gameserver/minecraft-bedrock/increase-slots", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/kick-ban-players", "gameserver/minecraft-bedrock/use-tp-command"]
---

> [!CAUTION]
> If you upload the world via the File Manager or SFTP as described below, the world files must not be an archive such as `.zip` or `.mcworld`. Unzip the world beforehand. Make sure that the folder name remains unchanged.

> [!TIP]
> You can upload a world as a `.mcworld` or `.zip` file in the dashboard on the **Worlds** page via **Upload**. It is unpacked automatically there.

1. **Stop server**\
   Stop your Minecraft Bedrock Edition server.

2. **Open file browser**\
   Open your dashboard, select your server and go to the file browser **or** connect to your server via SFTP. You can find instructions here: [Establish SFTP connection](/tutorials/gameserver/establish-sftp-connection).

3. **Upload world**\
   Upload your new world into the `worlds` folder.

4. **Open the Config Editor**\
   Navigate to the **Config Editor** in the dashboard.

5. **Change the world name**\
   In the **World** group, enter the folder name of your uploaded world in the **World name** field (e.g. `New World`). The Config Editor writes it as `level-name` to the `server.properties` file.

6. **Save and start**\
   Click **Review and save** and start your server.
