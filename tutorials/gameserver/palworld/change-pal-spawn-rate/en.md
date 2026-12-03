---
slug: "change-pal-spawn-rate"
language: "en"
title: "How to Change the Pal Spawn Rate on Your Palworld Server"
description: "Change the Pal spawn rate on a Palworld server"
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
short_title: "Change Pal Spawn Rate"
sort: 13
related: ["gameserver/palworld/change-pal-capture-rate", "gameserver/palworld/change-pal-damage", "gameserver/palworld/change-player-damage", "gameserver/palworld/change-server-name"]
---

You can adjust how many Pals spawn on the map. In the dashboard, the setting is called **Wild Pal spawn rate**.

## Change the spawn rate in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, click the **Game rates** category. There you find the **Wild Pal spawn rate** setting. Alternatively, search for "spawn" in the search field at the top, or in **Expert mode** for the key `PalSpawnNumRate`.

3. **Change the value**\
   Enter the value you want. You can choose from `0.5` to `3`; the default is `1`. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the spawn rate via SFTP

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

4. **Adjust spawn rate**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   PalSpawnNumRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0.5` | Fewer Pals |
| `1.0` | Default |
| `2.0` | Twice as many Pals |

> [!WARNING]
> High values can affect server performance.
