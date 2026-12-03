---
slug: "change-drop-rate"
language: "en"
title: "How to Change the Drop Rate on Your Palworld Server"
description: "Change the drop rate on a Palworld server"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Drop Rate"
sort: 5
related: ["gameserver/palworld/adjust-hunger-stamina", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-equipment-durability"]
---

You can adjust the amount of items dropped when gathering and by defeated enemies. **Gathering yield** applies to resources from mining and gathering, **Enemy loot** to defeated enemies and Pals.

## Change the drop rate in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   On the left under **Settings**, click the **Game rates** category. There you find the **Gathering yield** and **Enemy loot** settings. Alternatively, search for "Gathering yield" in the search field at the top, or in **Expert mode** for the key `CollectionDropRate`.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Gathering yield** | `0.5` to `3` | `1` |
   | **Enemy loot** | `0.5` to `3` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the drop rate via SFTP

> [!WARNING]
> Make sure your server is stopped before editing the config file. Changes to the `PalWorldSettings.ini` will otherwise be overwritten by the game.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config file**\
   Open the file `PalWorldSettings.ini` at:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Adjust drop rate**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   CollectionDropRate=1.000000
   EnemyDropItemRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0.5` | Half drops |
| `1.0` | Default |
| `2.0` | Double drops |
| `3.0` | 3x drops, the maximum in the Config Editor |
