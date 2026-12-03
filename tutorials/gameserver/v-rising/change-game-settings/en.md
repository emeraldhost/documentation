---
slug: "change-game-settings"
language: "en"
title: "How to Change the Game Settings on Your V Rising Server"
description: "Change game settings on a V Rising server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Game Settings"
sort: 6
related: ["gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-save-interval", "gameserver/v-rising/change-server-description"]
---

You set the game rules of your V Rising server in the dashboard in the **Config Editor**. You have two options: pick a ready-made V Rising preset or set the game rules yourself.

## Choose a preset

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select a preset**\
   Under **General**, select the desired preset in the **Game rules preset** field:

   | Option | Value in the file |
   |--------|-------------------|
   | **None (own game rules)** | empty (default) |
   | **Standard PvP** | `StandardPVP` |
   | **Standard PvP easy** | `StandardPvP_Easy` |
   | **Standard PvP hard** | `StandardPvP_Hard` |
   | **Standard PvE** | `StandardPvE` |
   | **Standard PvE easy** | `StandardPvE_Easy` |
   | **Standard PvE hard** | `StandardPvE_Hard` |
   | **Duo PvP** | `DuoPvP` |
   | **Solo PvP** | `SoloPvP` |
   | **Hardcore PvP** | `HardcorePvP` |
   | **Level 30 PvP** | `Level30PvP` |
   | **Level 30 PvE** | `Level30PvE` |
   | **Level 50 PvP** | `Level50PvP` |
   | **Level 50 PvE** | `Level50PvE` |
   | **Level 70 PvP** | `Level70PvP` |
   | **Level 70 PvE** | `Level70PvE` |
   | **Custom** | `Custom` |

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> Some settings may no longer apply after the save file has been created for the first time.

## Set your own game rules

While a preset is selected, its game rules apply. Your own game rules only apply when the **Game rules preset** field is set to **None (own game rules)**. This also applies if you use your own `ServerGameSettings.json` in the `save-data/Settings` folder.

1. **Turn off the preset**\
   In the **Config Editor** under **General**, set the **Game rules preset** field to **None (own game rules)**.

2. **Adjust the game rules**\
   Adjust the desired values under **Game rules**, **PvP and sieges**, **Castles**, **Rates and costs**, **World and time**, **Vampire and enemy stats** and **PvP time windows**. The **Config Editor** writes them into the file `save-data/Settings/ServerGameSettings.json`.

3. **Restart the server**\
   Save the settings and restart your server.

> [!TIP]
> Nested settings that the **Config Editor** does not offer as separate fields can be changed directly in the file `save-data/Settings/ServerGameSettings.json`. Stop your server first.
