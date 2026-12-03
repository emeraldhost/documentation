---
slug: "change-hp-regeneration"
language: "en"
title: "How to Change HP Regeneration on Your Palworld Server"
description: "Change HP regeneration on a Palworld server"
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
short_title: "Change HP Regeneration"
sort: 9
related: ["gameserver/palworld/change-equipment-durability", "gameserver/palworld/change-guild-settings", "gameserver/palworld/change-max-dropped-items", "gameserver/palworld/change-pal-capture-rate"]
---

You can adjust how quickly the health of players and Pals regenerates. The settings are shown in **Expert mode**.

## Change the HP regeneration in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   Switch to **Expert mode** at the top and, on the left under **Settings**, click the **Game rates** category. There you find the **Player health regeneration**, **Player health regeneration while sleeping**, **Pal health regeneration** and **Pal health regeneration in the Palbox** settings. Alternatively, search for "health regeneration" or for the key `PlayerAutoHPRegeneRate` in the search field at the top.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Player health regeneration** | `0.1` to `5` | `1` |
   | **Player health regeneration while sleeping** | `0.1` to `5` | `1` |
   | **Pal health regeneration** | `0.1` to `5` | `1` |
   | **Pal health regeneration in the Palbox** | `0.1` to `5` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the HP regeneration via SFTP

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

4. **Adjust HP regeneration**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   PlayerAutoHPRegeneRate=1.000000
   PlayerAutoHpRegeneRateInSleep=1.000000
   PalAutoHPRegeneRate=1.000000
   PalAutoHpRegeneRateInSleep=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0.5` | Slower regeneration |
| `1.0` | Default |
| `2.0` | Double regeneration |
| `5.0` | 5x regeneration |
