---
slug: "change-world-seed"
language: "en"
title: "How to Change the World Seed on Your Minecraft Bedrock Edition Server"
description: "Step-by-step instructions on how to change the world seed on your Minecraft Bedrock Edition server."
tags: []
date: "2025-06-27"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Seed"
sort: 5
related: ["gameserver/minecraft-bedrock/change-view-distance", "gameserver/minecraft-bedrock/change-world-border", "gameserver/minecraft-bedrock/create-backup", "gameserver/minecraft-bedrock/delete-world"]
---

The world seed determines how the world is generated. It only affects **newly generated worlds** – your existing world keeps its seed. For the new seed to take effect, the server therefore needs a new world.

1. **Open the dashboard**\
   Open the dashboard of your Minecraft Bedrock Edition server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the seed**\
   In the **World** group, enter the desired seed in the **Seed** field, for example `1111132940`. The Config Editor writes it as `level-seed` to the `server.properties` file.

4. **Set a new world**\
   Enter a new name in the **World name** field of the same group. On the next start the server creates a new world with your seed under this name, your old world is kept in the `worlds` folder.

   > [!NOTE]
   > If you want to keep the current world name, delete your old world instead as described in [Delete world](/tutorials/gameserver/minecraft-bedrock/delete-world). Without one of these two steps the server simply keeps loading your old world and the new seed has no effect.

5. **Save and restart**\
   Click **Review and save** and choose **Restart**. The world is now generated using your new seed.

> [!CAUTION]
> If you delete your old world, it is lost permanently. Create a [backup](/tutorials/gameserver/minecraft-bedrock/create-backup) beforehand if you still need it later.

> [!TIP]
> You can find out the seed of an existing world by entering the command `/seed` in the game. If you leave the **Seed** field empty, the server generates a random seed.
