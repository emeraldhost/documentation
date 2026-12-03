---
slug: "change-egg-hatching-time"
language: "en"
title: "How to Change the Egg Hatching Time on Your Palworld Server"
description: "Change the egg hatching time on a Palworld server"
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
short_title: "Change Egg Hatching Time"
sort: 6
related: ["gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-drop-rate", "gameserver/palworld/change-equipment-durability", "gameserver/palworld/change-guild-settings"]
---

You can adjust how long Pal eggs take to hatch. The value is in **hours** and applies to the largest egg (Huge Egg); smaller eggs hatch correspondingly faster.

## Change the hatching time in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **Huge egg hatching time** setting. Alternatively, search for "hatching" in the search field at the top, or in **Expert mode** for the key `PalEggDefaultHatchingTime`.

3. **Change the value**\
   Enter the value you want. You can choose from `0` to `240` hours; the default is `1`. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the hatching time via SFTP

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

4. **Adjust hatching time**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   PalEggDefaultHatchingTime=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0` | Instant hatching |
| `1.0` | 1 hour (default) |
| `24.0` | 1 day |
| `72.0` | 3 days |

> [!NOTE]
> Since the 1.0 release, the default value is `1` hour. On servers created before 1.0, the value entered in the config still applies (previous default: `72`).
