---
slug: "configure-pvp"
language: "en"
title: "How to Configure PvP and PvE on Your DayZ Server"
description: "Configure PvP and PvE on a DayZ server"
tags: []
date: "2026-04-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["dayz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Configure PvP"
sort: 7
related: ["gameserver/dayz/change-map", "gameserver/dayz/change-time", "gameserver/dayz/create-backup", "gameserver/dayz/download-savegame"]
---

You can adjust damage to bases and containers in the **Config Editor** and damage between players via the `serverDZ.cfg`.

## In the Config Editor

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust settings**\
   In the **World and time** section you find these switches:

   | Switch | Description |
   |---------|-------------|
   | **No base damage** | When on, built fences, gates and towers can no longer be damaged or destroyed. |
   | **No container damage** | When on, tents, barrels and crates take no more damage. |
   | **Use the mission cfggameplay.json** (Expert mode) | Loads the mission's `cfggameplay.json` file for extended gameplay settings. |

4. **Restart the server**\
   Save the setting and restart your server.

## In the serverDZ.cfg

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open serverDZ.cfg**\
   Open the file `serverDZ.cfg` in the root directory of your server.

4. **Adjust setting**\
   Find the following value and adjust it. If the line is missing, add it:

   ```text
   disableDamageSystem = 0;
   ```

   | Setting | Description | Values |
   |---------|-------------|--------|
   | `disableDamageSystem` | Damage system (PvP) | `0` = enabled, `1` = disabled |

5. **Start the server**\
   Save the file and start your server.

> [!TIP]
> For a pure **PvE server**, set `disableDamageSystem = 1`. Players will then not be able to damage each other.

> [!NOTE]
> Extended gameplay settings such as mechanics, movement and more can be configured in the `cfggameplay.json` in the mission folder once the **Use the mission cfggameplay.json** switch is on.
