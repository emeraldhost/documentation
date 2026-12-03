---
slug: "join-server"
language: "en"
title: "How to Join Your Citadel Forged with Fire Server"
description: "Join a Citadel Forged with Fire server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["citadel-forged-with-fire"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 5
related: ["gameserver/citadel-forged-with-fire/add-savegame", "gameserver/citadel-forged-with-fire/create-backup", "gameserver/citadel-forged-with-fire/download-savegame", "gameserver/citadel-forged-with-fire/kick-ban-players"]
---

You reach your Citadel Forged with Fire server through the in-game server browser by searching for the **name of your server**.

> [!IMPORTANT]
> Your server only appears in the public server list if the **Private server** switch in the **General** section is turned off in the dashboard in the **Config Editor**. After the installation it is turned on. Turn it off, click **Review and save** and choose **Restart**.

## Find connection details

> [!IMPORTANT]
> To join you need the **name of your server**. You set it in the **Config Editor** in the **Server name** field. The IP address as well as the Game Port and Query Port can be found in the **dashboard** – you do not need them for the search inside the game, but they matter if your server does not show up in the list.

## Join via the server browser

1. **Start Citadel Forged with Fire**\
   Launch the game and wait until the main menu has loaded.

2. **Open Join Game**\
   Select **Join Game** in the main menu. The server list opens.

3. **Search for your server**\
   Enter the name of your server in the search field of the server list.

4. **Join**\
   Select your server from the list and click **Join**.

5. **Create your character**\
   The first time you join you create your character. Your progress is then stored on the server and loaded again the next time you join.

> [!NOTE]
> There is no menu entry for a direct connection via `IP:Port` in Citadel Forged with Fire. The server browser is the intended way onto your server – just search for the server name there.

> [!NOTE]
> **Password protected server**\
> If a join password is set in the **Config Editor** in the **Server password** field, you need it when connecting. Left empty, your server is open. Only share the password with the players who are supposed to get onto your server.

## Which ports does Citadel Forged with Fire use?

> [!NOTE]
> A server occupies several ports. The Game Port and the Query Port use **UDP**:
>
> | Configuration value | Purpose |
> |---------------------|---------|
> | `ConnectionPort` | Game Port – the actual player connection to the server runs through this one |
> | `QueryPort` | Query Port – your server registers with the server list through this one and is found there |
> | `SteamPort` | Communication with Steam |
>
> You can see which ports apply to your server in the **dashboard**. EmeraldHost assigns the Game Port and the Query Port for your server and writes them to `Game.ini` on every start. You cannot change these values.

## Server cannot be found

> [!WARNING]
> **Server does not appear in the list**\
> If your server does not show up in the server browser, first check whether the **Private server** switch is turned off in the **Config Editor**. Restart your server afterwards. Right after the first start it can also take a few minutes until the server appears in the list.

> [!CAUTION]
> **The join button cannot be clicked**\
> The port in `Engine.ini` must match the Game Port. The dashboard writes it on every start as `Port=` to the `[URL]` section of the file `/Citadel/Saved/Config/WindowsServer/Engine.ini`, you do not need to enter anything there. Restart your server. If joining still does not work afterwards, contact support.

> [!NOTE]
> **Where is the configuration?**\
> The configuration files of your server are located in the `/Citadel/Saved/Config/WindowsServer/` folder.
