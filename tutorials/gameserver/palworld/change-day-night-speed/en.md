---
slug: "change-day-night-speed"
language: "en"
title: "How to Change the Day/Night Speed on Your Palworld Server"
description: "Change the day/night speed on a Palworld server"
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
short_title: "Change Day/Night Speed"
sort: 4
related: ["gameserver/palworld/broadcast-message", "gameserver/palworld/adjust-hunger-stamina", "gameserver/palworld/change-drop-rate", "gameserver/palworld/change-egg-hatching-time"]
---

You can adjust the speed of the day-night cycle separately for day and night.

## Change the day and night speed in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   On the left under **Settings**, click the **Game rates** category. There you find the **Day speed** and **Night speed** settings. Alternatively, search for "speed" in the search field at the top, or in **Expert mode** for the key `DayTimeSpeedRate`.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Day speed** | `0.1` to `5` | `1` |
   | **Night speed** | `0.1` to `5` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the day and night speed via SFTP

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

4. **Adjust speed**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   DayTimeSpeedRate=1.000000
   NightTimeSpeedRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0.5` | Twice as long day/night time |
| `1.0` | Default |
| `2.0` | Half as long day/night time |

> [!TIP]
> A lower value means longer days/nights, a higher value means shorter ones.
