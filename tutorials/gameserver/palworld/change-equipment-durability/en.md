---
slug: "change-equipment-durability"
language: "en"
title: "How to Change Equipment Durability on Your Palworld Server"
description: "Change equipment durability on a Palworld server"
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
short_title: "Change Equipment Durability"
sort: 7
related: ["gameserver/palworld/change-drop-rate", "gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-guild-settings", "gameserver/palworld/change-hp-regeneration"]
---

You can adjust how quickly equipment and tools wear out. In the dashboard, the setting is called **Equipment wear** and is shown in **Expert mode**.

## Change the durability in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   Switch to **Expert mode** at the top and, on the left under **Settings**, click the **Game rates** category. There you find the **Equipment wear** setting. Alternatively, search for "Equipment wear" or for the key `EquipmentDurabilityDamageRate` in the search field at the top.

3. **Change the value**\
   Enter the value you want. You can choose from `0` to `5`; the default is `1`. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the durability via SFTP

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

4. **Adjust durability**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entry in it and change only the value:

   ```text
   EquipmentDurabilityDamageRate=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Description |
|-------|-------------|
| `0` | No wear |
| `0.5` | Slower wear |
| `1.0` | Default |
| `2.0` | Faster wear |
