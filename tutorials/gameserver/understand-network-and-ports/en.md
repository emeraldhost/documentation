---
slug: "understand-network-and-ports"
language: "en"
title: "How to Understand the Network and Ports of Your Game Server"
description: "See on the Network page which ports your game server has, what they are for and how to copy the address"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Understand Network and Ports"
sort: 3
related: ["gameserver/server-overview-and-power", "gameserver/change-subdomain", "domains/connect-server-to-domain", "gameserver/use-config-editor"]
---

On the **Network** page you see every port reserved for your game server and copy the ready-to-use connection address. A **port** is a number that, together with the IP address, decides which program on the server accepts a connection. The IP address is your server's street address, the port is the door of the apartment.

## Open the network page

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Select network**\
   Click **Network** in the left sidebar.

If you are not the owner of the team, your role needs the **View Network** permission. Without it, the entry is greyed out. Once your server's runtime has expired, the dashboard only takes you to the **Overview**.

> [!NOTE]
> The **Network** page is for viewing only. You cannot add, remove or change ports here.

## What the page shows

The ports are split into two areas. Each port appears as a tile with its name and its address in the format `IP:Port`, e.g. `169.254.169.254:25565`.

### Game ports

"Your game uses these ports automatically. Do not use them for your own services."

- The first tile is always the **Game port**, the default port your players connect to.
- Further tiles show ports your game also needs. Their name comes from the game. Next to the name you often see the start variable that passes the port to the game. The **Game port** tile carries such a badge too (`GAME PORT`).
- For some ports, an info icon shows a short explanation of what the port is for.

In some games, players do not connect through the game port but through another port. That tile then carries the **Connection port** badge. The address in the header and in the **Overview** uses exactly this port.

!["Game ports" section of an Enshrouded server with the "Game port" tile (169.254.169.254:15636) and the highlighted "Query Port" tile with the "Connection port" badge (169.254.169.254:15637)](images/02-verbindungsport.en.webp)

Below the tiles, a hint following the pattern "… would be port …, but it is not allocated to your server." can appear. Your game would normally use this port as well, but it does not belong to your server and is therefore not shown as a tile.

### Free-to-use ports

"Use these ports for anything you like, TCP or UDP. No firewall whitelisting required."

You only see this area if extra ports that are not game ports are allocated to your server. Each tile is called **Additional port**. You can use such ports e.g. for a plugin or program with its own web interface. To do so, enter the port number in its settings.

If your server has no ports at all, the page shows **No ports found**.

## Which port is for what

| Port | What for | Use it yourself? |
| ---- | -------- | ---------------- |
| **Game port** | Your players connect through it, unless a tile is marked **Connection port**. | No, your game uses it. |
| **Connection port** | The port your players enter when connecting, if it differs from the game port. | No, your game uses it. |
| Other **Game ports** | Ports your game uses as well. | No, otherwise it disturbs your game. |
| **Additional port** | Free for your own services, TCP or UDP. | Yes, unless the tile is marked **Connection port**. |

> [!WARNING]
> Do not put your own service on a game port, e.g. in a plugin configuration. If your game no longer starts afterwards or players can no longer connect, change the port in the plugin configuration back.

## Copy the address

1. **Choose a tile**\
   On the **Network** page, find the tile of the port you need.

2. **Copy**\
   Click the tile. The full address of IP address and port is now in your clipboard.

   !["Network" page with the "Game port" tile (169.254.169.254:25565) under "Game ports" (1) and an additional port under "Free-to-use ports" (2)](images/01-netzwerk-ports.en.webp)

> [!TIP]
> The fastest way to copy the address for your players is directly in your server's header. To learn how, see [Overview and power](/tutorials/gameserver/server-overview-and-power).

## Ports in the sidebar

At the top of the left sidebar you also find the most important details:

- At the very top is the address to connect. A click copies it.
- **Additional Ports:** a list with the **Game Port** first and the other ports of your game. A click on a row copies only the port number.

![Sidebar with the address 169.254.169.254:25565 at the top (1) and the "Additional Ports" list with the "Game Port" first (2)](images/03-seitenleiste-ports.en.webp)

The info icon next to **Additional Ports** reminds you: "Some games differ from the standard game port. Check the correct port before establishing a connection."

## Subdomain instead of IP address

Instead of the IP address and port, you can give your players a subdomain, e.g. `play.emerald.game`. It is easier to remember and stays the same when the IP address and port change, e.g. when you switch the performance class. Whether your players still need a port with the subdomain is shown in the header: if the subdomain is followed by a colon and a port, they have to enter it too.

To learn how to create or change a subdomain, see [Change subdomain](/tutorials/gameserver/change-subdomain). If you want to connect your own domain to your server, see [Connect a server to your domain](/tutorials/domains/connect-server-to-domain).

## Next steps

- [Overview and power](/tutorials/gameserver/server-overview-and-power)
- [Change subdomain](/tutorials/gameserver/change-subdomain)
- [Use Config Editor](/tutorials/gameserver/use-config-editor)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
