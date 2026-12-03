---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your Soldat Server"
description: "Add mods, custom maps and scripts to a Soldat server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soldat"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/soldat/add-admin", "gameserver/soldat/create-backup", "gameserver/soldat/join-server", "gameserver/soldat/kick-ban-players"]
---

Soldat has two completely different kinds of mods. Classic mods – different Gostek graphics, weapon images, sounds and menus – are **purely client-side**: they live in the Soldat folder on the player's PC and are loaded there through a startup parameter. They do not belong on your server.

On the server side you extend your game in two ways:

- **Custom maps**, which the server transfers to the players automatically
- **Server scripting** (ScriptCore 3) for your own game rules and management features

## Add custom maps

Maps are the most practical way to customize your server. They come as `.pms` files and belong in the `maps` folder on your server.

1. **Download the map**\
   Download the map you want. You need the `.pms` file.

2. **Upload the map**\
   Open your server's dashboard and click **Worlds** in the left sidebar. There you see all maps of your server. Click **Upload** and choose the `.pms` file or a `.zip` containing the map. The map name may only contain letters, digits, `_` and `-`.

   Alternatively, upload the `.pms` file via [SFTP](/tutorials/gameserver/establish-sftp-connection) into the `maps` folder.

3. **Stop the server**\
   Stop your server via the dashboard.

4. **Add the map to the rotation**\
   Open the file `mapslist.txt` in the main directory of your server via SFTP or in the File Manager and add the map – one map per line:

   ```text
   ctf_Ash
   ctf_Laos
   ctf_Run
   ```

5. **Start the server**\
   Save the file and start your server.

> [!IMPORTANT]
> The map name is entered **without a path and without the `.pms` extension**, but **with the game mode prefix** (for example `ctf_`). Spelling is case-sensitive – on your Linux server this matters. If the file is called `ctf_Laos.pms`, the list must contain exactly `ctf_Laos`.

> [!WARNING]
> **Empty lines** in `mapslist.txt` cause loading errors. If you add a map that is not in the `maps` folder, or write its name in the wrong upper and lower case, the server cannot load it and plays the map `Arena` instead. So only add a map once it shows up on the **Worlds** page.

You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds). Upload your own textures and scenery in the File Manager or via SFTP into the `textures` and `scenery-gfx` folders.

### Manage maps while the server is running

As a logged-in admin you can also adjust the rotation in the game:

| Command | Description |
|---------|-------------|
| `/addmap <map name>` | Add a map to the running rotation |
| `/delmap <map name>` | Remove a map from the rotation |
| `/map <map name>` | Switch to a specific map right away |
| `/nextmap` | Switch to the next map |
| `/restart` | Restart the current round |

> [!NOTE]
> `/delmap` can only remove maps that were previously added with `/addmap`. Make permanent changes in `mapslist.txt`.

## Transfer maps to players automatically

So that your fellow players do not have to install your custom maps themselves, the server transfers them when they join. This is controlled by the `Allow_Download` setting in the `[NETWORK]` section of `soldat.ini`:

```text
Allow_Download=1
```

`Allow_Download` is set to `1` out of the box – so you only need to check it if downloads do not work. Stop your server before editing `soldat.ini` via [SFTP](/tutorials/gameserver/establish-sftp-connection), and start it again afterwards.

> [!NOTE]
> Maps, scenery and textures are transferred over TCP on **Game Port + 10**. You can see which ports apply to your server in the **dashboard**.

## Enable server scripting

The actual mod system for Soldat servers is server-side scripting (ScriptCore 3). It lets you build your own game modes, statistics, automations and management commands.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Turn on scripting**\
   Set the following in the `[NETWORK]` section of `server.ini`:

   ```text
   Scripting=1
   ```

3. **Upload the script**\
   Upload your script via [SFTP](/tutorials/gameserver/establish-sftp-connection) into its own subfolder:

   ```text
   scripts/<script name>/
   ```

4. **Create the configuration file**\
   Create the file `sc3.cfg` in the script folder:

   ```text
   [Config]
   Name=MyScript
   MainFile=main.pas
   Sandboxed=2
   ```

5. **Start the server**\
   Start your server and check in the server console whether the script compiled without errors.

### Options in sc3.cfg

| Option | Meaning |
|--------|---------|
| `Name` | Required, at most 20 characters – appears in every console output for this script |
| `MainFile` | Entry file of the script, `main.pas` by default |
| `Debug` | Enable additional debug output |
| `Sandboxed` | File access of the script: `0` the whole drive, `1` the server folder, `2` only its own script data (default) |
| `AllowDlls` | Allows the script to load external libraries |
| `AllowIniEdit` | Allows the script to read and write `soldat.ini` and `server.ini` – only works with `Sandboxed=1` |
| `Gamemod` | Registers the server in the lobby as a gamemod server |
| `Legacy` | Compatibility mode for older scripts (ScriptCore 2) |

The file also supports the sections `[SearchPaths]` and `[Defines]`.

> [!IMPORTANT]
> Keep `Sandboxed` at `2` wherever possible. With `0` a script may access the whole drive – only install scripts from sources you trust.

> [!TIP]
> **Behavior on errors**\
> If a script crashes, `OnScriptCrash` controls what happens: recompile, shut down the server, ignore it or disable the script.

## What does not belong on the server

> [!NOTE]
> Classic Soldat mods from the **game's** `mods/` folder are loaded through the client startup parameter `-mod <name>`. They only change what is displayed on the player's PC and cannot be enforced on the Soldat server. Use custom maps and server scripting on the server instead.

> [!WARNING]
> Always stop your server before editing configuration files. Changes to `mapslist.txt`, `soldat.ini` and `server.ini` are only read when the server starts.

> [!TIP]
> To learn how to give yourself admin permissions so you can switch maps and game modes in the game, see [Add Admin](/tutorials/gameserver/soldat/add-admin).
