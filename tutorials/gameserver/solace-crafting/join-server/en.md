---
slug: "join-server"
language: "en"
title: "How to Join Your Solace Crafting Server"
description: "Join a Solace Crafting server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["solace-crafting"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 4
related: ["gameserver/solace-crafting/add-savegame", "gameserver/solace-crafting/create-backup", "gameserver/solace-crafting/download-savegame"]
---

Solace Crafting offers two ways onto a dedicated server from the main menu: the **server list** and the **direct connection**. For the direct connection you use the **Game Port** of your server, not the Query Port.

## Find connection details

> [!IMPORTANT]
> You can find the IP address as well as the **Game Port** and the **Query Port** of your server in the **dashboard**. Always use the values shown there to join – there are no fixed default values.

## Enter the ports in the server configuration

Solace Crafting reads the Game Port and the Query Port from its configuration file `servercfg.dat`. The dashboard writes these values into the file itself on every start (`port` and `steamQueryPort`), matching the ports assigned to your server. You do not have to enter anything here.

> [!WARNING]
> Do not change `port` and `steamQueryPort` by hand in `servercfg.dat`. The dashboard overwrites your change again on the next start anyway.

## Join via the server list

1. **Start Solace Crafting**\
   Launch the game and wait until the main menu has loaded.

2. **Open the server list**\
   Select **Multiplayer: Server List** in the main menu.

3. **Select your server**\
   Look for your server in the list and select it.

4. **Enter the password**\
   If a password is set for your server, you are asked for it when joining.

## Connect directly via IP

The direct connection works regardless of whether your server shows up in the server list.

1. **Open the direct connection**\
   Select **Multiplayer: Direct Connect** in the main menu.

2. **Enter the server address**\
   Enter the IP address and the **Game Port** of your server, for example:

   ```text
   169.254.169.254:27015
   ```

   > [!IMPORTANT]
   > Use the **Game Port** here, not the Query Port. Take the IP and port from your dashboard.

3. **Enter the password**\
   For a password protected server, additionally enter the server password.

4. **Connect**\
   Confirm your input to join the server.

## Private server

Whether your server is publicly visible is set in the dashboard in the **Config Editor** in the **General** section with the **Private server** toggle. The dashboard writes the value into `servercfg.dat` as `isPrivate` on every start, so a change directly in the file is overwritten.

| Toggle | Meaning |
|--------|---------|
| off (default) | The server appears in the public server list |
| on | The server does **not** appear in the list – joining only via direct connection |

Restart your server after a change.

> [!TIP]
> A private server is the easiest way to run a closed round: only share the IP address and Game Port with the players who should join.

## Which ports does Solace Crafting use?

> [!NOTE]
> A Solace Crafting server uses two ports:
>
> | Configuration value | Protocol | Purpose |
> |---------------------|----------|---------|
> | `port` | TCP | Game Port – players connect through this one |
> | `steamQueryPort` | UDP | Query Port – Steam queries the server status through this one |
>
> You can see which values apply to your server in the **dashboard**.

> [!WARNING]
> **Server is not found**\
> If your server does not appear in the server list, first check that the **Private server** toggle in the **Config Editor** is switched off and that you restarted your server afterwards. Independently of that, you can always reach your server via the direct connection using the IP address and Game Port.
