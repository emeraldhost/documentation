---
slug: "set-port"
language: "en"
title: "How to Set the Game Server Port Correctly on Your FiveM Server"
description: "Set the game server port correctly on a FiveM server"
tags: []
date: "2026-04-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["fivem"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Port"
sort: 3
related: ["gameserver/fivem/kick-ban-players", "gameserver/fivem/set-license-key", "gameserver/fivem/set-steam-web-api-key", "gameserver/fivem/set-up-database"]
---

EmeraldHost assigns the port of your FiveM server. You do not have to enter it yourself, neither in the `server.cfg` nor in the **txAdmin setup**: it is set automatically on every server start, with and without txAdmin. You cannot choose a different port.

## Where is the server.cfg located?

Depending on how you set up txAdmin, the `server.cfg` can be located in different places:

| Setup | Path |
|-------|------|
| Without txAdmin | `/home/container/server.cfg` |
| txAdmin with the existing `server.cfg` | `/home/container/server.cfg` |
| txAdmin Recipe / Deployer | `/home/container/txData/<ProfileName>/server.cfg` |
| Manual import | The path you specified during import |

Without txAdmin your server always starts with the `server.cfg` in the main directory. With txAdmin it uses the `server.cfg` of your txAdmin profile. With txAdmin switched on, the **Config Editor** edits exactly this file once the setup in txAdmin is finished.

> [!TIP]
> You can also edit the `server.cfg` directly via the **CFG Editor** in the txAdmin web interface.

## Find the correct port

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Read the port**\
   On the **Overview**, the **Server Information** box shows the address of your server including the port (`IP:port`) under **IP Address**.

> [!NOTE]
> The port of the txAdmin web interface is a different one. You find it in the **Config Editor** in **Expert mode** under **txAdmin port**, see [Enable txAdmin](/tutorials/gameserver/fivem/enable-txadmin).

## Set the port in server.cfg

You do not have to do this yourself:

- **Without txAdmin** the dashboard rewrites the `endpoint_add_tcp` and `endpoint_add_udp` lines of the `server.cfg` in the main directory with your server's port on every start.
- **With txAdmin** txAdmin sets your server's port itself on start. That is why these two lines are locked in the **Config Editor** for the `server.cfg` of your txAdmin profile.

> [!WARNING]
> If you change `endpoint_add_tcp` or `endpoint_add_udp` by hand in the `server.cfg` in the main directory, your change is overwritten again on the next start.
