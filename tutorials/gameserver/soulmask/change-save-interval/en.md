---
slug: "change-save-interval"
language: "en"
title: "How to Change the Save Interval on Your Soulmask Server"
description: "Change save interval on a Soulmask server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Save Interval"
sort: 15
related: ["gameserver/soulmask/kick-ban-players", "gameserver/soulmask/set-admin-password", "gameserver/soulmask/set-server-password", "gameserver/soulmask/setup-shifting-sands"]
---

You can configure how often the server saves the game state. There are two intervals:

- **Snapshot world every** – How often the server snapshots the world state in memory
- **Write to disk every** – How often the server writes the world to the `world.db` file on disk

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust intervals**\
   In the **World and saving** section, adjust the values in the following fields (in seconds, `60` to `7200` each):

   | Field | Default | Description |
   |-------|---------|-------------|
   | **Snapshot world every** | `600` (10 minutes) | Snapshots the world state in memory |
   | **Write to disk every** | `900` (15 minutes) | Writes the world to the `world.db` file. Anything after that is lost in a crash. |

4. **Restart the server**\
   Save the settings and restart your server.

> [!TIP]
> Lower values mean more frequent saves and less data loss in case of a crash, but may affect performance. The default values are recommended for most servers.
