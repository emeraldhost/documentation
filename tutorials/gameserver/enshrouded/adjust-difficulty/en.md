---
slug: "adjust-difficulty"
language: "en"
title: "How to Adjust the Difficulty on Your Enshrouded Server"
description: "Adjust the difficulty on an Enshrouded server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Adjust Difficulty"
sort: 3
related: ["gameserver/enshrouded/add-admin", "gameserver/enshrouded/add-savegame", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded offers four predefined difficulty presets as well as **Custom**, which lets you set every individual game setting yourself. You set both in the dashboard in the **Config Editor**.

## Choose a preset

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select difficulty**\
   In the **General** category, choose the desired value in the **Difficulty** field:

   | Option | Value in the file | Description |
   |-------|-------|-------------|
   | **Default** | `Default` | Balanced standard experience |
   | **Relaxed** | `Relaxed` | Fewer enemies, more resources |
   | **Hard** | `Hard` | More and tougher enemies |
   | **Survival** | `Survival` | Additional survival mechanics (hunger, harsher penalties) |
   | **Custom** | `Custom` | All values freely adjustable (see below) |

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> On every start the dashboard writes the selected difficulty into `enshrouded_server.json` as `gameSettingsPreset`. If you change `gameSettingsPreset` directly in the file, the value is overwritten on the next start.

## Set custom values

The individual game settings only take effect with the difficulty **Custom**. As long as another difficulty is selected, the fields in the Config Editor are locked.

1. **Choose Custom**\
   In the **Config Editor**, set the **Difficulty** field in the **General** category to **Custom**.

2. **Adjust the values**\
   Adjust the values in the **Player**, **World** and **Enemies** categories (see the tables below).

3. **Save**\
   Save your changes. Enshrouded rewrites `enshrouded_server.json` itself when it shuts down, so the Config Editor stops a running server to save.

The values are stored in the `gameSettings` section of `enshrouded_server.json`. If you prefer to edit the file via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first, otherwise it overwrites your changes when it shuts down. Times are stored in nanoseconds in the file and shown in minutes in the Config Editor.

### Player

| Field in the Config Editor | Key | Range | Default |
|-----------|---------|-------------|-------------|
| **Health** | `playerHealthFactor` | `0.25` – `4` | `1` |
| **Mana** | `playerManaFactor` | `0.25` – `4` | `1` |
| **Stamina** | `playerStaminaFactor` | `0.25` – `4` | `1` |
| **Body heat** | `playerBodyHeatFactor` | `0.5` – `2` | `1` |
| **Diving time** | `playerDivingTimeFactor` | `0.5` – `2` | `1` |
| **Weapon durability** | `enableDurability` | on / off | on |
| **Starving costs health** | `enableStarvingDebuff` | on / off | off |
| **Food buff duration** | `foodBuffDurationFactor` | `0.5` – `2` | `1` |
| **Time until starving** | `fromHungerToStarving` | `5` – `20` minutes | `10` minutes |
| **Tombstone on death** | `tombstoneMode` | **Backpack materials**, **Everything**, **No tombstone** | **Backpack materials** |
| **Glider turbulence** | `enableGliderTurbulences` | on / off | on |
| **Combat experience** | `experienceCombatFactor` | `0.25` – `2` | `1` |
| **Mining experience** | `experienceMiningFactor` | `0` – `2` | `1` |
| **Exploration and quest experience** | `experienceExplorationQuestsFactor` | `0.25` – `2` | `1` |
| **Skill cost** (Expert mode) | `perkCostFactor` | `0.25` – `2` | `1` |
| **Refund on reset** (Expert mode) | `perkUpgradeRecyclingFactor` | `0` – `1` | `0.5` |

### World

| Field in the Config Editor | Key | Range | Default |
|-----------|---------|-------------|-------------|
| **Time in the Shroud** | `shroudTimeFactor` | `0.5` – `2` | `1` |
| **Weather** | `weatherFrequency` | **Off**, **Rare**, **Normal**, **Often** | **Normal** |
| **Fishing** | `fishingDifficulty` | **Very easy** to **Very hard** | **Normal** |
| **Mining speed** | `miningDamageFactor` | `0.5` – `2` | `1` |
| **Plant growth** | `plantGrowthSpeedFactor` | `0.25` – `2` | `1` |
| **Resource yield** | `resourceDropStackAmountFactor` | `0.25` – `2` | `1` |
| **Workshop speed** | `factoryProductionSpeedFactor` | `0.25` – `2` | `1` |
| **Day length** | `dayTimeDuration` | `2` – `60` minutes | `30` minutes |
| **Night length** | `nightTimeDuration` | `2` – `60` minutes | `12` minutes |
| **Curses in the Shroud** | `curseModifier` | **Rare**, **Normal**, **Often** | **Normal** |
| **Flame level for altars in the Shroud** | `flameLevelFogRemoval` | `0` – `20` | `11` |

### Enemies

| Field in the Config Editor | Key | Range | Default |
|-----------|---------|-------------|-------------|
| **Enemy amount** | `randomSpawnerAmount` | **Few**, **Normal**, **Automatic**, **Many**, **Extreme** | **Normal** |
| **Simultaneous attackers** | `aggroPoolAmount` | **Few**, **Normal**, **Many**, **Extreme** | **Normal** |
| **Enemy damage** | `enemyDamageFactor` | `0.25` – `5` | `1` |
| **Enemy health** | `enemyHealthFactor` | `0.25` – `4` | `1` |
| **Enemy stamina** | `enemyStaminaFactor` | `0.5` – `2` | `1` |
| **Enemy perception** | `enemyPerceptionRangeFactor` | `0.5` – `2` | `1` |
| **Boss damage** | `bossDamageFactor` | `0.2` – `5` | `1` |
| **Boss health** | `bossHealthFactor` | `0.2` – `5` | `1` |
| **Attack frequency** | `threatBonus` | `0.25` – `4` | `1` |
| **Passive enemies** | `pacifyAllEnemies` | on / off | off |
| **Taming when startled** | `tamingStartleRepercussion` | **Keep progress**, **Lose some progress**, **Lose all progress** | **Lose some progress** |

Fields marked (Expert mode) only appear once you switch to **Expert mode** in the **Config Editor**.
