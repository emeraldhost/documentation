---
slug: "enable-pvp"
language: "en"
title: "How to Enable PvP on Your Palworld Server"
description: "Enable PvP on a Palworld server"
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
short_title: "Enable PvP"
sort: 25
related: ["gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-raids", "gameserver/palworld/add-mods"]
---

You can enable PvP mode so that players can fight each other. To do so, you turn on two settings together: **PvP** and **Players can hurt players**.

## Enable PvP in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **PvP** and **Players can hurt players** settings. Alternatively, search for "PvP" in the search field at the top, or in **Expert mode** for the key `bIsPvP`.

3. **Change the values**\
   Turn on **PvP** and **Players can hurt players**. Both are off by default. Only with both settings can players deal damage to each other. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Enable PvP via SFTP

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

4. **Enable PvP**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   bIsPvP=True
   bEnablePlayerToPlayerDamage=True
   ```

5. **Start the server**\
   Save the file and start your server.

## More PvP settings

| Setting in the Config Editor | Entry in the file | Default | Description |
|------------------------------|-------------------|---------|-------------|
| **Players can hurt players** (**Gameplay** category) | `bEnablePlayerToPlayerDamage` | `False` | Players can damage each other |
| **Friendly fire** (**Gameplay** category) | `bEnableFriendlyFire` | `False` | Guild members can damage each other |
| **Pick up other guilds' death drops** (**Players and guilds** category) | `bCanPickupOtherGuildDeathPenaltyDrop` | `False` | Players may pick up the death drops of players from other guilds |
