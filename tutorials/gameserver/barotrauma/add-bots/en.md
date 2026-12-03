---
slug: "add-bots"
language: "en"
title: "How to Add Bots on Your Barotrauma Server"
description: "Add bots on a Barotrauma server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["barotrauma"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Bots"
sort: 2
related: ["gameserver/barotrauma/add-admin", "gameserver/barotrauma/add-custom-ranks", "gameserver/barotrauma/add-mods", "gameserver/barotrauma/add-savegame"]
---

Bots play along as crew members and take on tasks such as steering the submarine or repairing damage. This is handy when only a few players are online.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set the bot count**\
   In the **Round and game mode** section, enter how many bots should play along in the **Bots** field (`0` to `16`, default `0`).

4. **Choose the bot mode**\
   In the **Bot mode** field directly below, choose how bots are spawned:

   | Option | Description |
   |--------|-------------|
   | **Fixed number** (default) | Always as many bots as you entered play along |
   | **Fill free slots** | Bots only replace missing players |

5. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The upper limit for bots is `MaxBotCount` in the `serversettings.xml` file (`16` after installation). There is no field for it in the **Config Editor**. You change it while the server is stopped via [SFTP](/tutorials/gameserver/establish-sftp-connection) or in the **Config Editor** in **Expert mode** in the raw file.
