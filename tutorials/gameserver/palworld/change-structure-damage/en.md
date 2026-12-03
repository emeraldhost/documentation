---
slug: "change-structure-damage"
language: "en"
title: "How to Change Structure Damage on Your Palworld Server"
description: "Change structure damage on a Palworld server"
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
short_title: "Change Structure Damage"
sort: 16
related: ["gameserver/palworld/change-player-damage", "gameserver/palworld/change-server-name", "gameserver/palworld/change-work-speed", "gameserver/palworld/change-xp-rate"]
---

You can adjust how much damage buildings and structures take. **Damage to buildings** applies to damage from attacks, **Building decay** to the decay of buildings outside a base.

## Change the building damage in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   On the left under **Settings**, click the **World and bases** category. There you find the **Damage to buildings** and **Building decay** settings. Alternatively, search for "buildings" in the search field at the top, or in **Expert mode** for the key `BuildObjectDamageRate`.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Damage to buildings** | `0.5` to `3` | `1` |
   | **Building decay** | `0` to `10` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the building damage via SFTP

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

4. **Adjust building damage**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   BuildObjectDamageRate=1.000000
   BuildObjectDeteriorationDamageRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Damage to buildings | Building decay |
|-------|---------------------|----------------|
| `0` | not possible in the Config Editor (lowest value: `0.5`) | No decay |
| `0.5` | Half damage | Half as fast decay |
| `1.0` | Default | Default |
| `2.0` | Double damage | Twice as fast decay |
