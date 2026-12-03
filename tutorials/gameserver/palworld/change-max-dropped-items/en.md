---
slug: "change-max-dropped-items"
language: "en"
title: "How to Change the Maximum Dropped Items on Your Palworld Server"
description: "Change maximum dropped items on a Palworld server"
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
short_title: "Change Max Dropped Items"
sort: 10
related: ["gameserver/palworld/change-guild-settings", "gameserver/palworld/change-hp-regeneration", "gameserver/palworld/change-pal-capture-rate", "gameserver/palworld/change-pal-damage"]
---

You can set how many items may lie on the ground at the same time. In the dashboard, the setting is called **Dropped items** and is shown in **Expert mode**.

## Change the limit in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   Switch to **Expert mode** at the top and, on the left under **Settings**, click the **World and bases** category. There you find the **Dropped items** setting. Alternatively, search for "Dropped items" or for the key `DropItemMaxNum` in the search field at the top.

3. **Change the value**\
   Enter the value you want. You can choose from `100` to `10000`; the default is `3000`. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

> [!NOTE]
> How long dropped items stay before they disappear is set in the same category under **Dropped items despawn after** (default: `0.5` hours). The dashboard writes this value to `PalWorldSettings.ini` on every start, so changing `DropItemAliveMaxHours` directly in the file has no effect.

## Change the limit via SFTP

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

4. **Adjust limit**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   DropItemMaxNum=3000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `1000` | Fewer items on the ground |
| `3000` | Default |
| `5000` | More items on the ground |

> [!WARNING]
> High values can affect server performance.
