---
slug: "improve-performance"
language: "en"
title: "How to Improve Performance on Your Minecraft Java Edition Server"
description: "Improve performance on a Minecraft Java Edition server"
tags: []
date: "2026-08-20"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Improve Performance"
sort: 31
related: ["gameserver/minecraft/fix-server-crashes", "gameserver/minecraft/set-java-arguments", "gameserver/minecraft/increase-slots", "gameserver/minecraft/install-mods"]
---

If your Minecraft server lags, spark shows you what costs the performance. Then you adjust the right settings, for example in the **Config Editor**.

## Understanding lag

A Minecraft server calculates the game world in so-called ticks, and **20 ticks per second (TPS)** is the normal value. If the server can no longer keep up with 20 TPS, everything noticeably slows down: mobs move jerkily, plants grow with a delay and broken blocks briefly reappear.

Not every "lag" is server lag. Three things are often confused:

- **Server lag**: The TPS drops below 20. Affects all players at the same time.
- **Connection lag**: A high ping between player and server. Only affects individual players. The server can still run at a stable 20 TPS.
- **Client FPS**: A low frame rate is caused by the player's own PC and has nothing to do with the server.

This guide is about server lag and about how to find and fix its cause.

## How to find the cause with spark

[spark](https://spark.lucko.me/) is a free performance profiler for Minecraft servers. It shows you the current TPS, the server's load and, most importantly, **what exactly** is consuming the tick time. Instead of guessing, you see the cause in black and white.

> [!TIP]
> A detailed guide to spark on all platforms, including lag spikes, report views and typical problem patterns, can be found in [Setup spark](/tutorials/gameserver/minecraft/addons/setup-spark).

> [!NOTE]
> **spark is already included in Paper**\
> Since Minecraft **1.21**, Paper ships with spark built in. If your server runs Paper 1.21 or newer, there is nothing to install. The commands below work right away.

### Installing spark

For older versions or other server software, download spark from [spark.lucko.me](https://spark.lucko.me/download) (mod versions alternatively via [Modrinth](https://modrinth.com/mod/spark)):

1. **Download the matching version**\
   Choose **Bukkit** if your server runs Paper, Purpur or Spigot, or **Forge**, **NeoForge** or **Fabric** for modded servers. On Fabric, spark also requires the [Fabric API](https://modrinth.com/mod/fabric-api).

2. **Upload the file**\
   On plugin servers, upload the `.jar` file to the `plugins` folder (see [Install Plugins](/tutorials/gameserver/minecraft/install-plugins)); on modded servers, upload it to the `mods` folder (see [Install Mods](/tutorials/gameserver/minecraft/install-mods)).

3. **Restart the server**\
   Restart your server so spark gets loaded.

### Using spark

You can run the commands in-game (with [OP rights](/tutorials/gameserver/minecraft/grant-op-rights)) or via the console in the dashboard.

> [!WARNING]
> In the console, all commands must be entered without `/`!

!["Live Console" card with the start lines of the server, the input with the command spark profiler start is highlighted](images/01-konsole-spark.en.webp)

| Command | Description |
| ------- | ----------- |
| `/spark tps` | Shows the current TPS and CPU usage |
| `/spark health` | Shows a health report with TPS, CPU, RAM and disk usage |
| `/spark profiler start` | Starts the profiler |
| `/spark profiler stop` | Stops the profiler and creates the report link |

### Creating a profiler report

1. **Start the profiler**\
   Run `/spark profiler start` while the lag is occurring.

2. **Play as usual**\
   Let the profiler run for 5–10 minutes so enough data is collected.

3. **Stop the profiler**\
   Run `/spark profiler stop`. spark gives you a link to the finished report.

4. **Open the report**\
   Open the link in your browser.

### Reading the report

The spark viewer shows a call tree with percentages: the higher the value, the more tick time the entry consumes. Expand the largest entries and work your way down. Rough rules of thumb:

- **Entity entries near the top** (e.g. `entityTick`): Too many mobs, items or hoppers, see the measures further below.
- **Chunk or world generation entries**: Too many chunks are being loaded or generated. Lower the view distance and set a world border.
- **A plugin or mod name near the top**: This plugin is causing the lag. Update it, configure it more conservatively or remove it.

## Quick wins

> [!TIP]
> Create a [backup](/tutorials/gameserver/minecraft/create-backup) before making bigger changes to the configuration.

### View distance and simulation distance

The two most effective settings live in the `server.properties` file. You find them in the **Config Editor** in the **World** group:

- **View distance** (`view-distance`) determines how many chunks the server loads and sends around each player. Fewer chunks mean significantly less load. See [Change View Distance](/tutorials/gameserver/minecraft/change-view-distance) for sensible values.
- **Simulation distance** (`simulation-distance`) determines the radius in which mobs, redstone and plants are actively ticked. A lower simulation distance often saves the most tick time. Do not set it higher than the view distance. Details are in [Change Simulation Distance](/tutorials/gameserver/minecraft/change-simulation-distance).

![Config editor, search "distance", "World" card: the fields "View distance" with the value 8 (1) and "Simulation distance" with the value 6 (2) are highlighted](images/02-sichtweite-simulationsweite.en.webp)

If your server is running, the Config Editor stops it when you save, because Minecraft rewrites `server.properties` on shutdown. Keep **Restart** selected so it starts again right away.

How to work with the Config Editor is shown in [Use the Config Editor](/tutorials/gameserver/use-config-editor).

### More performance values in the Config Editor

If your server runs Paper or Purpur, the **Config Editor** shows further values that save load in **Expert mode** in the **Network and performance** group:

| Setting | Effect |
| ------- | ------ |
| **Active animals up to** | Animals further away move less often |
| **Active monsters up to** | Monsters further away move less often |
| **Monster limit** | Maximum of monsters at the same time per player |
| **Entity broadcast range** | How far players see creatures and items. Less saves performance, creatures then show up later |
| **Chunk send rate** | How many chunks a player gets per second. Higher loads faster and costs bandwidth |

![Config editor in expert mode, "Network and performance" card: "Active animals up to" with 16 (1), "Active monsters up to" with 24 (2) and "Monster limit" with 50 (3) are highlighted](images/03-netzwerk-und-leistung.en.webp)

At the top of the same group, you choose the **Java flag preset**. If your server runs Paper or Purpur, **Aikar’s flags** give you fewer lag spikes. When to choose which preset and how to add your own Java arguments is shown in [Set Java Arguments](/tutorials/gameserver/minecraft/set-java-arguments).

The **Anti-Xray** setting in the **Gameplay** group hides ores from X-ray mods and texture packs, but costs some performance.

### Paper configuration

If your server runs Paper or Purpur, you can apply further optimizations in the file `config/paper-world-defaults.yml`. In the **Config Editor**, you open it in **Expert mode** under **Files** as `paper-world-defaults.yml`. Alternatively, connect via [SFTP](/tutorials/gameserver/establish-sftp-connection). All settings are described in the [official Paper documentation](https://docs.papermc.io/paper/reference/world-configuration). These ones demonstrably help:

![The file paper-world-defaults.yml in the expert mode of the config editor with max-entity-collisions: 4, optimize-explosions: true and redstone-implementation: ALTERNATE_CURRENT](images/04-paper-welten.en.webp)

| Setting | Default | Effect |
| ------- | ------- | ------ |
| `misc.redstone-implementation` | `VANILLA` | `ALTERNATE_CURRENT` calculates redstone much more efficiently |
| `environment.optimize-explosions` | `false` | `true` speeds up explosions (TNT, creepers) by caching entity lookups |
| `hopper.disable-move-event` | `false` | `true` disables the `InventoryMoveItemEvent` and relieves servers with many hoppers |
| `collisions.max-entity-collisions` | `8` | A lower value (e.g. `4`) reduces the load of large mob crowds |

The changes only take effect after a restart. When saving in the Config Editor, choose **Restart**. If you changed the file via SFTP, restart the server afterwards.

> [!WARNING]
> Only enable `hopper.disable-move-event` if none of your plugins rely on this event (e.g. protection plugins that log item movements).

## The right server software

Vanilla is by far the slowest server software. **Paper** contains hundreds of performance optimizations, which is why it comes pre-installed on EmeraldHost servers by default. **Purpur** builds on Paper and offers additional configuration options.

If your server still runs Vanilla and you don't need mods, switching to Paper is the single most effective measure. Create a [backup](/tutorials/gameserver/minecraft/create-backup) first.

You change the software via **Actions** → **Change Version**: select Paper in the **Server Platform** field. In the review, keep **Change version only** selected, so the version changes without deleting files and your worlds stay. **Change version + Delete files**, on the other hand, deletes all existing files and completely reinstalls the server. Your server restarts during the change. The individual steps can be found in [Change Version](/tutorials/gameserver/minecraft/change-version).

!["Change version" dialog, step 1 of 5 "Server Platform": the platform Paper is selected and highlighted](images/05-server-plattform-paper.en.webp)

## Further measures against lag

The most common sources of lag in practice and what helps against them:

- **Too many entities**: Huge mob farms, thousands of items on the ground or long hopper chains cost a lot of tick time. Limit the size of farms, pick up item drops promptly and replace unnecessary hoppers (e.g. with water transport).
- **Large redstone contraptions**: Permanently running clocks and machines keep ticking even when nobody uses them. Build in off switches.
- **Widely scattered players**: Every player loads their own chunk area. A [world border](/tutorials/gameserver/minecraft/change-world-border) keeps the world compact and prevents new chunks from being generated all the time.
- **Too many plugins or mods**: Every plugin costs performance. Remove what you don't use. The spark report shows you which plugins consume the most time.

## If the RAM is permanently full

If `/spark health` permanently shows nearly full RAM usage, even the best optimization won't help anymore: more players, plugins and mods simply need more memory. In that case, give your server more memory via **Change Resources**, see [Change Resources](/tutorials/gameserver/change-resources).

The [metrics](/tutorials/gameserver/view-metrics) also show you when the memory was at its limit. There you then see the hint "More memory (RAM) helps here. A faster class does not change this."

## Daily restarts

A daily restart of your server can fix memory leaks (RAM leaks) and keep performance stable.

> [!NOTE]
> Since EmeraldHost 2.0, you can set up automatic restarts and backups yourself in the dashboard under **Schedules**, see [Set Up Scheduled Tasks](/tutorials/gameserver/set-up-scheduled-tasks).
