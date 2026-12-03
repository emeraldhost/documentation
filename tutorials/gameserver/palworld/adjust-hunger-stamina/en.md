---
slug: "adjust-hunger-stamina"
language: "en"
title: "How to Adjust Hunger and Stamina on Your Palworld Server"
description: "Adjust hunger and stamina on a Palworld server"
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
short_title: "Adjust Hunger & Stamina"
sort: 3
related: ["gameserver/palworld/add-admin", "gameserver/palworld/broadcast-message", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-drop-rate"]
---

You can set how quickly hunger and stamina decrease for players and Pals. The settings are shown in **Expert mode**.

## Change hunger and stamina in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   Switch to **Expert mode** at the top and, on the left under **Settings**, click the **Game rates** category. There you find the **Player hunger rate**, **Player stamina use**, **Pal hunger rate** and **Pal stamina use** settings. Alternatively, search for "hunger" or for the key `PlayerStomachDecreaceRate` in the search field at the top.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Player hunger rate** | `0.1` to `5` | `1` |
   | **Player stamina use** | `0.1` to `5` | `1` |
   | **Pal hunger rate** | `0.1` to `5` | `1` |
   | **Pal stamina use** | `0.1` to `5` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change hunger and stamina via SFTP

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

4. **Adjust values**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   PlayerStomachDecreaceRate=1.000000
   PlayerStaminaDecreaceRate=1.000000
   PalStomachDecreaceRate=1.000000
   PalStaminaDecreaceRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0.5` | Slower consumption (easier) |
| `1.0` | Default |
| `2.0` | Faster consumption (harder) |

> [!NOTE]
> The spelling `Decreace` in the parameter is intentional and must be used exactly as shown.
