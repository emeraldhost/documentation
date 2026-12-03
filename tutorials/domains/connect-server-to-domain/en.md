---
slug: "connect-server-to-domain"
language: "en"
title: "How to Connect Your Server to Your Domain"
description: "Link a game server, root server or TeamSpeak server to your domain or a subdomain with one click using Connect Server"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Connect Server"
sort: 6
related: ["domains/manage-dns-records", "domains/dns-records/minecraft-server", "domains/dns-records/teamspeak-server", "gameserver/change-subdomain"]
---

With **Connect Server** you make your game server, root server or TeamSpeak server reachable under your own domain, e.g. under `play.emerald.game` instead of an IP address. We create the required DNS records for you automatically, so you do not have to enter them by hand.

## Prerequisites

- An active domain with EmeraldHost that uses our nameservers (the **Overview** then shows **Default nameservers active** in the **Nameservers** box).
- The server belongs to the same team as the domain and has not expired.
- The team permission **DNS Records** and the permission to open the server.

## Connect a server

1. **Open DNS records**\
   Open your domain's dashboard and click **DNS Records** in the left sidebar.

2. **Open the dialog**\
   Click **Connect Server** at the top right. The **Connect Server** dialog opens.

   ![DNS records of a domain with the "Connect Server" button highlighted](images/01-server-verbinden-button.en.webp)

3. **Select the server**\
   Under **Server**, select the server you want to connect. The list is grouped into game servers, root servers and TeamSpeak servers and shows the location and address of each server. Use **Search server...** to find it faster. Suspended servers are marked **Suspended**.

   ![Open server list in the "Connect Server" dialog with the search term "Pixelschmiede" in the highlighted "Search server..." field (1) and the matches Pixelschmiede Survival in the Game server group and Pixelschmiede Voice in the TeamSpeak group, each with location and address](images/02-serverliste.en.webp)

4. **Set the subdomain**\
   Under **Subdomain**, enter the front part of the address, e.g. `play` for `play.emerald.game`. If you want to connect the domain itself, i.e. `emerald.game`, enter `@`. If you leave the field empty, we use the suggestion shown in grey in the field. It is built from the name of your server.

   !["Connect Server" dialog with the selected gameserver "Pixelschmiede Survival" (1), the subdomain "play" (2) and the "Connect" button (3)](images/03-server-und-subdomain.en.webp)

5. **Connect**\
   Click **Connect**. The message "Server connected successfully." appears and the new records are shown in the list.

6. **Test the connection**\
   Wait a few minutes, then connect in the game or in the TeamSpeak client using the new address, e.g. `play.emerald.game`.

> [!NOTE]
> You only see the **Connect Server** button if your team has at least one server you can connect and your domain already has at least one DNS record. If the list of DNS records is empty, first create a record via **Create DNS record** (see [Manage DNS records](/tutorials/domains/manage-dns-records)).

### Rules for the subdomain

The subdomain is either `@` or a single name made of letters, digits and hyphens, at most 63 characters long. Dots are not allowed, so `play.mc` does not work. A hyphen may not be at the start or the end.

## Which records are created

![DNS table after connecting: the SRV record "_minecraft._tcp.play" and the A record "play" with TTL 300s, both showing the gameserver "Pixelschmiede Survival" in the highlighted "Connected with" column (1)](images/04-verbunden-mit.en.webp)

| Server | Records created |
| --- | --- |
| Minecraft server (Java Edition and Bedrock Edition) | An A record (and AAAA for IPv6) for the subdomain plus an SRV record `_minecraft._tcp` with the port of your server |
| TeamSpeak server | An A record (and AAAA for IPv6) plus an SRV record `_ts3._udp` with the port of your server |
| FiveM server | An A record (and AAAA for IPv6) plus an SRV record `_cfx._udp` with the port of your server |
| All other game servers and root servers | Only the A record (and AAAA for IPv6) |

All records have a TTL of `300` seconds. The SRV record tells the game or the TeamSpeak client which port your server runs on. That is why the address without a port is enough for these servers.

> [!TIP]
> For servers without an SRV record, the domain only points to the IP address. If your server does not use the game's default port, add the port when connecting, e.g. `play.emerald.game:27015`.

In the **Connected with** column of the DNS records you see the name of your server next to each of these records. A click on it opens the server's dashboard.

### What happens automatically later

- If your game server moves to another host and gets a new IP address or a new port in the process, we update the connected records automatically.
- If the server is deleted, we remove the connected records as well.

## Error messages

| Message | What you can do |
| --- | --- |
| "This server is already connected to this domain with the same subdomain." | The connection already exists. Choose another subdomain if you want a second address. |
| "… record (…) already exists for "play.emerald.game". Delete it first or choose a different subdomain." | There is already a record under this name. Delete it under **DNS Records** or use another subdomain. |
| "A redirect already exists for this subdomain …" | A redirect occupies the name. Delete it under **Redirects** or choose another subdomain. |
| "The server was only partly connected …" | Some records were created, others were not. The message names both. Create the missing record by hand, or delete the created records and try again. |
| "No connectable servers found." | Your team has no server you can connect, e.g. because all have expired or are in another team. |

## Disconnect again

There is no separate disconnect button. Instead, under **DNS Records**, delete the records that show your server under **Connected with**: the A record, an AAAA record if there is one, and the SRV record. To do so, open the menu (**…**) in the row and choose **Delete**.

> [!WARNING]
> As soon as you delete the records, your server is no longer reachable under the domain. Players then have to connect via the IP address or another address again.

## Without Connect Server

If your server does not run at EmeraldHost or is in another team, you create the records by hand. These guides show how for individual games:

- [Connect your domain to a Minecraft server](/tutorials/domains/dns-records/minecraft-server)
- [Connect your domain to a FiveM server](/tutorials/domains/dns-records/fivem-server)
- [Connect your domain to a TeamSpeak server](/tutorials/domains/dns-records/teamspeak-server)

> [!TIP]
> You don't have your own domain? Your game servers also get a subdomain of their own with us. How to change it is explained in [Change subdomain](/tutorials/gameserver/change-subdomain).

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
