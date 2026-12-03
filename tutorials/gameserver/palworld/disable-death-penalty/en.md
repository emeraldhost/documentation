---
slug: "disable-death-penalty"
language: "en"
title: "How to Disable the Death Penalty on Your Palworld Server"
description: "Disable the death penalty on a Palworld server"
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
short_title: "Disable Death Penalty"
sort: 20
related: ["gameserver/palworld/change-xp-rate", "gameserver/palworld/create-backup", "gameserver/palworld/download-savegame", "gameserver/palworld/edit-server-config"]
---

You can set what players lose on death. In the dashboard, the setting is called **Death penalty**.

## Change the death penalty in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **Death penalty** setting. Alternatively, search for "Death penalty" in the search field at the top, or in **Expert mode** for the key `DeathPenalty`.

3. **Change the value**\
   Choose what players drop on death. The default is **Items**. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the death penalty via SFTP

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

4. **Adjust death penalty**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   DeathPenalty=None
   ```

5. **Start the server**\
   Save the file and start your server.

**Available values:**

| Choice in the Config Editor | Value in the file | Description |
|-----------------------------|-------------------|-------------|
| **Nothing** | `None` | No loss on death |
| **Items** | `Item` | Lose items only (default) |
| **Items and equipment** | `ItemAndEquipment` | Lose items and equipment |
| **Everything including Pals** | `All` | Lose everything (items, equipment and the Pals in the team) |

> [!NOTE]
> Since the 1.0 release, the default value is `Item`; the server defaults were aligned with the Normal difficulty of single player. On servers created before 1.0, the value entered in the config still applies (previous default: `All`).
