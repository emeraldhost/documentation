---
slug: "enable-hardcore-mode"
language: "en"
title: "How to Enable Hardcore Mode on Your Palworld Server"
description: "Enable hardcore mode on a Palworld server"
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
short_title: "Enable Hardcore Mode"
sort: 24
related: ["gameserver/palworld/edit-server-config", "gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-pvp", "gameserver/palworld/enable-raids"]
---

In hardcore mode, death is final: when a player dies, the character is deleted and starts over from scratch. In addition, you can set Pals that die in combat to be lost permanently.

## Enable hardcore mode in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **Hardcore** and **Pals are lost on death** settings. Alternatively, search for "Hardcore" in the search field at the top, or in **Expert mode** for the key `bHardcore`.

3. **Change the values**\
   Turn on **Hardcore** and, if you want, **Pals are lost on death**. Both are off by default. **Hardcore** carries the **Resets progress** badge, because characters that die are deleted. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Enable hardcore mode via SFTP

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

4. **Enable hardcore mode**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   bHardcore=True
   bPalLost=True
   ```

5. **Start the server**\
   Save the file and start your server.

## All parameters

| Setting in the Config Editor | Entry in the file | Default | Description |
|------------------------------|-------------------|---------|-------------|
| **Hardcore** | `bHardcore` | `False` | When a player dies, the character is deleted |
| **Pals are lost on death** | `bPalLost` | `False` | Pals are permanently lost on death |

> [!TIP]
> You can also enable the settings individually, e.g. only **Pals are lost on death** (`bPalLost=True`) without hardcore mode.
