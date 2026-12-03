---
slug: "change-world-settings"
language: "en"
title: "How to Change the World Settings of Your Stormforge Server"
description: "Adjust difficulty, death penalty, storms and multipliers of your Stormforge server in the Config Editor."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Settings"
sort: 5
related: ["gameserver/stormforge/change-world-seed", "gameserver/stormforge/pause-world-when-empty", "gameserver/stormforge/reset-world", "gameserver/stormforge/create-backup"]
---

The world settings of your Stormforge server are stored in the `worldSettings` block of the `settings.json` file in your server's main directory. On a dedicated server, players cannot change the world settings from the in-game menu. The easiest way to change them is the **Config Editor** in the dashboard, which writes the values into the file.

## Change the settings in the Config Editor

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and open the **Difficulty** section.

3. **Adjust values**\
   Choose the desired values (see the table below). You set the multipliers from `0.1` to `10`.

4. **Save and restart**\
   Click **Review and save** and choose **Restart**. The server is stopped for this, because it rewrites `settings.json` itself while it is running.

## Change the settings in settings.json

If you prefer to edit the file by hand, this is how it works:

1. **Stop the server**\
   Stop your server via the dashboard. Only edit the file while the server is stopped, because the running server rewrites it itself.

2. **Open settings.json**\
   Open the [File Manager](/tutorials/gameserver/use-file-browser) in the dashboard and choose **Edit** in the menu (⋮) next to the `settings.json` file. Alternatively, edit the file via [SFTP](/tutorials/gameserver/establish-sftp-connection):

   ```text
   /settings.json
   ```

3. **Adjust values**\
   Change the desired values in the `worldSettings` block (see the table below). Text values are written in quotes, numbers without. Decimal numbers use a dot, for example `0.5`.

4. **Save and start the server**\
   Save the file and start your server.

## Editable values

| Field in the Config Editor | Key | Meaning | Valid values | Default |
| --- | --- | --- | --- | --- |
| **Combat difficulty** | `combatDifficulty` | Combat difficulty. The game does not document what the individual levels change. | `Easy`, `Casual`, `Normal`, `Hard` | `Normal` |
| **Death penalty** | `deathPenalty` | What happens to your items when you die. `KeepAll`: you keep everything. `DropRecoverable`: you drop them and can recover them, the game leaves a bag for that. `LoseAll`: you lose everything. | `KeepAll`, `DropRecoverable`, `LoseAll` | `DropRecoverable` |
| **Moving storms** | `movingStormsDifficulty` | The chaos storms that sweep across the map and can hit your base. `Off` disables them, `Normal` is the standard. The game does not document what the remaining levels change. | `Off`, `Easy`, `Normal`, `Medium`, `Hard` | `Normal` |
| **Enemy health** | `enemyHealthScale` | Multiplier for enemy health. `1` is the standard, a smaller value means less health. | Number, in the Config Editor `0.1` to `10` | `1` |
| **Resource rate** | `resourceRate` | Multiplier for the resource rate. `1` is the standard. | Number, in the Config Editor `0.1` to `10` | `1` |
| **Durability loss** | `durabilityLossScale` | Multiplier for the durability loss of your equipment. `1` is the standard. | Number, in the Config Editor `0.1` to `10` | `1` |
| **World preset** | `worldPreset` | Difficulty preset. The game does not document what the individual presets change. | `Easy`, `Casual`, `Normal`, `Hard`, `Custom` | `Normal` |

In the **Config Editor**, the levels have readable names: `KeepAll` is **Keep everything**, `DropRecoverable` is **Drop items, recoverable** and `LoseAll` is **Lose everything**. The other values appear under their own names.

The seed in the same block is covered in [Change World Seed](/tutorials/gameserver/stormforge/change-world-seed). Whether the world pauses without players is set with a separate switch, see [Pause World When Empty](/tutorials/gameserver/stormforge/pause-world-when-empty).

## Example

Two values are changed in this excerpt of `settings.json`: you keep all items when you die (`deathPenalty`), and enemies have less health (`enemyHealthScale`).

```json
"worldSettings": {
    "seed": "",
    "name": "",
    "combatDifficulty": "Normal",
    "deathPenalty": "KeepAll",
    "resourceRate": 1,
    "worldPreset": "Normal",
    "enemyHealthScale": 0.5,
    "movingStormsDifficulty": "Normal",
    "durabilityLossScale": 1
},
```

> [!WARNING]
> **Invalid values prevent the start**\
> The server stops immediately on an unknown key, a misspelled text value, an empty file or invalid JSON. EmeraldHost catches part of this at start: unknown keys are removed automatically. A file that is not valid JSON is kept as `settings.json.invalid-<date>`, and a new `settings.json` with default values and your values from the dashboard is created. A wrong value such as `"combatDifficulty": "Hart"` is not repaired: the server will not start in that case. So when editing by hand, write the values exactly as shown in the table.

## Effect on an existing world

`combatDifficulty`, `enemyHealthScale`, `deathPenalty` and `movingStormsDifficulty` also apply to your existing world after the restart. The seed only affects a newly generated world. For `resourceRate`, `durabilityLossScale` and `worldPreset`, check in the game after the restart whether the change is active.

## Values that are overwritten on every start

EmeraldHost writes these keys into `settings.json` again on every start. Manual changes to them are lost, so change them in the **Config Editor** of the dashboard instead:

| Key | Source |
| --- | --- |
| `worldSettings.name` | Field **World name** in the Config Editor |
| `serverName` | Field **Server name**, see [Change Server Name](/tutorials/gameserver/stormforge/change-server-name) |
| `password` | Field **Server password**, see [Set Server Password](/tutorials/gameserver/stormforge/set-server-password) |
| `maxPlayers` | Field **Maximum players**, see [Change Max Players](/tutorials/gameserver/stormforge/change-max-players) |
| `port` | Game Port of your server from the dashboard |
| `localOnly`, `savesDirectory` | Fixed values (`false` and `saves`) |

`worldPrefabID` is managed as well. This key defines which world is loaded. In the **Config Editor** you see it in **Expert mode** as **Active world (ID)**, but you cannot change it there. You choose which world is loaded in the dashboard under **Worlds** or by hand in the file, see [Add Savegame](/tutorials/gameserver/stormforge/add-savegame). Leave all other keys that are not mentioned here unchanged.
