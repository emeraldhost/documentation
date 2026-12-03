---
slug: "increase-slots"
language: "en"
title: "How to Increase the Slots on Your Minecraft Bedrock Edition Server"
description: "Step-by-step instructions on how to increase the slots on your Minecraft Bedrock Edition server."
tags: []
date: "2025-06-19"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Increase Slots"
sort: 14
related: ["gameserver/minecraft-bedrock/enable-allowlist", "gameserver/minecraft-bedrock/grant-op-rights", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/kick-ban-players"]
---

1. **Open the dashboard**\
   Open the dashboard of your Minecraft Bedrock Edition server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust the number of players**\
   In the **General** group, enter the desired number in the **Maximum players** field. Values from `1` to `100` are allowed, after the installation it is set to `10`.

4. **Save and restart**\
   Click **Review and save** and choose **Restart**.

The Config Editor writes the value as `max-players` to the `server.properties` file.

> [!WARNING]
> Important: Make sure that your server has enough resources (such as RAM and CPU) to support the increased number of players.
