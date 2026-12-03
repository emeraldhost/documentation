---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Abiotic Factor Server"
description: "Add a savegame to an Abiotic Factor server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["abiotic-factor"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/abiotic-factor/add-admin", "gameserver/abiotic-factor/create-backup", "gameserver/abiotic-factor/download-savegame", "gameserver/abiotic-factor/join-server"]
---

In Abiotic Factor a savegame is always a **complete world folder**, not a single file. You upload that folder with all of its contents to your server and then make sure the server actually loads it.

> [!TIP]
> Create a [backup](/tutorials/gameserver/abiotic-factor/create-backup) of your current server save before uploading, in case you want to switch back later.

> [!NOTE]
> **Why do the paths look like Windows paths?**\
> Abiotic Factor only provides a Windows server program, which runs on your Linux server through a compatibility layer. That is why the folders on the server are named exactly as they are on Windows – for example `Saved/Config/WindowsServer`. This is intended.

## Find your local savegame

1. **Open the savegame folder**\
   Press `Windows key + R`, enter the following path and confirm with Enter:

   ```text
   %LocalAppData%\AbioticFactor\Saved\SaveGames
   ```

2. **Choose the right subfolder**\
   Open the folder whose name is a long sequence of numbers – that is your [SteamID64](/tutorials/gameserver/steamid64-find-out). Inside it, switch to the `Worlds` folder.

3. **Select the world folder**\
   Inside you find one folder per world. Choose the folder of the world you want to transfer – you need the **complete folder** including its contents.

> [!CAUTION]
> **Console savegames cannot be transferred**\
> Savegames from PlayStation 5, Xbox and the Windows Game Pass version **cannot** be moved to a dedicated server. The process described here only works with savegames from the PC version on Steam.

## Upload the savegame

1. **Stop the server**\
   Stop your server via the dashboard. While the server is running it writes to the save files itself.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Change to the following directory:

   ```text
   /AbioticFactor/Saved/SaveGames/Server/Worlds/
   ```

   > [!NOTE]
   > If the folder does not exist yet, start the server once so the folder structure is created. Stop it again afterwards before uploading the files.

4. **Note the existing world folder**\
   Check the name of the world folder your server currently uses. By default it is called `Cascade`.

5. **Upload the world folder**\
   Upload your complete world folder with all of its files into this directory.

6. **Match the folder name**\
   Rename the uploaded folder to exactly the name your server's world folder has (by default `Cascade`). Rename or delete the previous folder beforehand so there is no name collision.

   > [!TIP]
   > **Alternative via the world name**\
   > Instead of renaming the folder you can also tell the server which folder to load: in the dashboard, open the **Config Editor**, click the **World** category on the left under **Settings** and enter the name of your uploaded folder in the **Save name** field. Only letters, digits, `_` and `-` are allowed. If your folder name contains other characters, e.g. spaces, rename the folder accordingly first.

7. **Start the server**\
   Start your server. On startup it now loads your uploaded savegame.

> [!WARNING]
> The folder name and the configured world name have to match exactly – including upper and lower case. If they do not match, the server creates a **new, empty world** on startup instead of loading your savegame.

> [!NOTE]
> **Gameplay settings**\
> The difficulty and sandbox settings are stored in the `SandboxSettings.ini` file. On a dedicated server it sits inside the world folder itself:
>
> ```text
> /AbioticFactor/Saved/SaveGames/Server/Worlds/Cascade/SandboxSettings.ini
> ```
>
> So it is transferred automatically when you upload the complete world folder. You then change most of these settings in the **Config Editor** in the **World**, **Enemies** and **Players and items** categories. It always edits the `SandboxSettings.ini` of the world entered under **Save name**.
