---
slug: "change-player-damage"
language: "en"
title: "How to Change Player Damage on Your Palworld Server"
description: "Change player damage multiplier on a Palworld server"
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
short_title: "Change Player Damage"
sort: 14
related: ["gameserver/palworld/change-pal-damage", "gameserver/palworld/change-pal-spawn-rate", "gameserver/palworld/change-server-name", "gameserver/palworld/change-structure-damage"]
---

You can adjust how much damage players deal and take. The settings are shown in **Expert mode**.

## Change the player damage in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   Switch to **Expert mode** at the top and, on the left under **Settings**, click the **Game rates** category. There you find the **Damage dealt by players** and **Damage taken by players** settings. Alternatively, search for "Damage" or for the key `PlayerDamageRateAttack` in the search field at the top.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Damage dealt by players** | `0.1` to `5` | `1` |
   | **Damage taken by players** | `0.1` to `5` | `1` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the player damage via SFTP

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

4. **Adjust player damage**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   PlayerDamageRateAttack=1.000000
   PlayerDamageRateDefense=1.000000
   ```

5. **Start the server**\
   Save the file and start your server.

**Examples:**

| Value | Damage dealt by players | Damage taken by players |
|-------|-------------------------|-------------------------|
| `0.5` | Players deal half damage | Players take half damage and can take more |
| `1.0` | Default | Default |
| `2.0` | Players deal double damage | Players take double damage and can take less |

## All parameters

| Setting in the Config Editor | Entry in the file | Default | Description |
|------------------------------|-------------------|---------|-------------|
| **Damage dealt by players** | `PlayerDamageRateAttack` | `1.0` | How much damage players deal. Higher makes players stronger in combat. |
| **Damage taken by players** | `PlayerDamageRateDefense` | `1.0` | How much damage players take. Higher means players can take less. |
