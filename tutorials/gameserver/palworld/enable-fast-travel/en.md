---
slug: "enable-fast-travel"
language: "en"
title: "How to Enable or Disable Fast Travel on Your Palworld Server"
description: "Enable or disable fast travel on a Palworld server"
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
short_title: "Enable Fast Travel"
sort: 23
related: ["gameserver/palworld/download-savegame", "gameserver/palworld/edit-server-config", "gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-pvp"]
---

You can set whether players can use fast travel. In the dashboard, the setting is called **Fast travel**.

## Set fast travel in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **Fast travel** setting. Alternatively, search for "Fast travel" in the search field at the top, or in **Expert mode** for the key `bEnableFastTravel`.

3. **Change the value**\
   Turn **Fast travel** on or off. The default is on. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Set fast travel via SFTP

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

4. **Set fast travel**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   bEnableFastTravel=True
   ```

5. **Start the server**\
   Save the file and start your server.

| Value | Description |
|-------|-------------|
| `True` | Fast travel enabled (default) |
| `False` | Fast travel disabled |
