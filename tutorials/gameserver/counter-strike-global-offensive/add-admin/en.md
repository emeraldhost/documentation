---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Counter-Strike Global Offensive Server"
description: "Add an admin to a Counter-Strike Global Offensive server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-global-offensive"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/counter-strike-global-offensive/add-mods", "gameserver/counter-strike-global-offensive/create-backup", "gameserver/counter-strike-global-offensive/join-server", "gameserver/counter-strike-global-offensive/kick-ban-players"]
---

Counter-Strike Global Offensive does **not** ship with an admin system. In-game admin rights are only available through **SourceMod**.

> [!NOTE]
> **Requirement**\
> Metamod:Source and SourceMod are already included with the installation of your server. If you removed them or want to update them, see [Add Mods](/tutorials/gameserver/counter-strike-global-offensive/add-mods) for how to do that.

## Find the SteamID

For the admin list you need the SteamID in the format `STEAM_0:x:xxxxxxx`.

> [!TIP]
> The quickest way to get the SteamID of a connected player is the command `status` in the server console. Alternatively you can look it up on the [SteamID](/tutorials/gameserver/steamid64-find-out) website; besides the SteamID64 it also shows the required `STEAM_0:` notation.

## Add an admin

1. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

2. **Open the file**\
   Open the following file:

   ```text
   /csgo/addons/sourcemod/configs/admins_simple.ini
   ```

3. **Add the player**\
   Add one admin per line. A line is structured like this:

   ```text
   "<SteamID | !IP | Steam name>" "[immunity level:]<flags | @group>" ["password"]
   ```

   Examples:

   ```text
   "STEAM_0:1:16"		"bce"			// generic, kick, unban for this SteamID, no immunity
   "STEAM_0:1:12345678"	"99:z"			// all permissions, immunity level 99
   "!169.254.169.254"	"5:z"			// all permissions for this IP, immunity level 5
   ```

4. **Apply the changes**\
   Save the file and enter the following command in the server console:

   ```text
   sm_reloadadmins
   ```

   Alternatively restart your server.

> [!NOTE]
> A `!` in front of an entry marks an IP address. If you enter a Steam name instead, you should set a password in the third column – otherwise any player using that name can claim the permissions.

## Permission flags at a glance

| Flag | Name | Meaning |
|------|------|---------|
| `a` | reservation | Reserved slot access |
| `b` | generic | Generic admin status – required for every admin |
| `c` | kick | Kick other players |
| `d` | ban | Ban other players |
| `e` | unban | Remove bans |
| `f` | slay | Slay or harm players |
| `g` | changemap | Change the map or major gameplay features |
| `h` | cvar | Change most ConVars |
| `i` | config | Execute config files |
| `j` | chat | Special chat privileges |
| `k` | vote | Start or create votes |
| `l` | password | Set a password on the server |
| `m` | rcon | Use RCON commands |
| `n` | cheats | Change `sv_cheats` or use cheat commands |
| `o` – `t` | custom1 – custom6 | Custom groups 1 to 6 |
| `z` | root | Enables all flags and ignores immunity |

> [!IMPORTANT]
> The flag `b` (generic) is mandatory for every admin. Without it an entry is not treated as an admin. Anyone who should get full permissions gets `z` instead.

> [!NOTE]
> The immunity level goes in front of the colon. An admin with a higher level can kick or ban admins with a lower level, but not the other way around. A value of `0` means no immunity, and the flag `z` (root) ignores immunity levels entirely.

## Use the admin menu

1. **Join the server**\
   Connect to your server. See [Join Server](/tutorials/gameserver/counter-strike-global-offensive/join-server) for how to do that.

2. **Open the menu**\
   Open the admin menu with the command `sm_admin` in the game console or with `!admin` or `/admin` in the chat.

## Alternative: admins.cfg

Instead of `admins_simple.ini` you can also add admins in the KeyValues format:

```text
/csgo/addons/sourcemod/configs/admins.cfg
```

```text
Admins
{
	"Player name"
	{
		"auth"		"steam"
		"identity"	"STEAM_0:1:12345678"
		"flags"		"abcdef"
	}
}
```

> [!NOTE]
> SourceMod reads both files. It is best to use only one of them so you keep track of your admins.

> [!TIP]
> To learn how to remove players from your server as an admin, see [Kick & Ban Players](/tutorials/gameserver/counter-strike-global-offensive/kick-ban-players).
