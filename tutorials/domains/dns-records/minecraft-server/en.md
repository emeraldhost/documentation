---
slug: "minecraft-server"
language: "en"
title: "How to Connect Your Domain to a Minecraft Server"
description: "Connect a domain to a Minecraft server"
tags: []
date: "2026-04-02"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Minecraft Server"
sort: 2
related: ["domains/connect-server-to-domain", "domains/dns-records/fivem-server", "domains/dns-records/teamspeak-server"]
---

You can make your Minecraft server reachable via your own domain, so players can connect using e.g. `play.emerald.game` or `emerald.game` instead of an IP address.

> [!TIP]
> **Faster with Connect Server**\
> If your server runs at EmeraldHost in the same team as your domain, you do not have to enter anything by hand. With **Connect Server** on the **DNS Records** page we create the A record and the SRV record automatically. How this works is explained in [Connect a server to your domain](/tutorials/domains/connect-server-to-domain). You need the steps below if your server runs elsewhere or you want to create the records yourself.

## Requirements

- A domain with EmeraldHost
- The IP address and port of your Minecraft server (you can find these in the **dashboard** of your server)

## Connect with subdomain (e.g. play.emerald.game)

1. **Open DNS records**\
   Open your domain's dashboard and click **DNS Records** in the left sidebar.

2. **Create A record**\
   Click **Create DNS record** and fill in the dialog as follows:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **A Record (IPv4)** |
   | **Name** | `play` |
   | **Value** | Your server IP address |

   Click **Create**.

   !["Create DNS record" dialog with record type "A Record (IPv4)" (1) and name "play" with the IP address of the Minecraft server as value (2)](images/01-a-eintrag-erstellen.en.webp)

3. **Create SRV record**\
   Click **Create DNS record** again and create an SRV record so Minecraft can find the correct port:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **SRV Record** |
   | **Service** | `_minecraft` |
   | **Protocol** | **TCP** |
   | **Domain** | `play` |
   | **Priority** | `0` |
   | **Weight** | `5` |
   | **Port** | Your server port |
   | **Target** | `play.emerald.game` |

   Click **Create**. We add the dot at the end of the target automatically.

   !["Create DNS record" dialog with an SRV record for the Minecraft server: service "_minecraft" (1), protocol TCP, domain "play", priority 0, weight 5, port 25566 (2) and the target play.emerald.game (3)](images/02-srv-eintrag-erstellen.en.webp)

4. **Test connection**\
   Wait a few minutes for the DNS changes to take effect, then connect in-game using `play.emerald.game`.

## Connect without subdomain (e.g. emerald.game)

1. **Open DNS records**\
   Open your domain's dashboard and click **DNS Records** in the left sidebar.

2. **Create A record**\
   Click **Create DNS record** and fill in the dialog as follows:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **A Record (IPv4)** |
   | **Name** | `@` |
   | **Value** | Your server IP address |

   Click **Create**.

3. **Create SRV record**\
   Click **Create DNS record** again and create an SRV record so Minecraft can find the correct port:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **SRV Record** |
   | **Service** | `_minecraft` |
   | **Protocol** | **TCP** |
   | **Domain** | leave empty |
   | **Priority** | `0` |
   | **Weight** | `5` |
   | **Port** | Your server port |
   | **Target** | `emerald.game` |

   Click **Create**. We add the dot at the end of the target automatically.

4. **Test connection**\
   Wait a few minutes for the DNS changes to take effect, then connect in-game using `emerald.game`.

> [!NOTE]
> DNS changes can take up to 48 hours to propagate worldwide. However, they are usually available within a few minutes.

> [!TIP]
> If your server uses the default port `25565`, the A record alone is sufficient. The SRV record is only needed if your server uses a different port.
