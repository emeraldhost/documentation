---
slug: "kick-ban-players"
language: "en"
title: "How to Kick and Ban Players on Your Minecraft Bedrock Edition Server"
description: "Kick and ban players on a Minecraft Bedrock Edition server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Kick & Ban Players"
sort: 16
related: ["gameserver/minecraft-bedrock/increase-slots", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/upload-world", "gameserver/minecraft-bedrock/use-tp-command"]
---

You can kick players using in-game commands, via the server console or in the dashboard on the **Players** page. The Minecraft Bedrock Dedicated Server has no ban command.

## Kick a player

Enter the following command in the chat or server console (in the console without `/`):

```text
/kick <name>
```

The player is removed from the server but can rejoin.

> [!TIP]
> Alternatively, you can kick a player by gamertag in the dashboard on the **Players** page via **Kick player**. This only works while your server is running and the player is online.

## Ban a player

The Bedrock Dedicated Server has no `/ban` command and no ban list. If you want to keep players out permanently, use the [allowlist](/tutorials/gameserver/minecraft-bedrock/enable-allowlist): while it is on, only the players you added to it can join your server.

## Unban a player

Since there is no ban list, there is nothing to unban. If a player is kept out by the allowlist, add them to the allowlist as described in [Enable the allowlist](/tutorials/gameserver/minecraft-bedrock/enable-allowlist).

## All commands

| Command | Description |
|---------|-------------|
| `/kick <name>` | Kick a player |
| `allowlist add <name>` | Add a player to the allowlist (server console) |
| `allowlist remove <name>` | Remove a player from the allowlist (server console) |
