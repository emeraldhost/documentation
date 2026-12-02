---
slug: "teamspeak-server"
language: "en"
title: "How to Connect Your Domain to a TeamSpeak Server"
description: "Connect a domain to a TeamSpeak server"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "TeamSpeak Server"
sort: 3
related: ["domains/connect-server-to-domain", "domains/dns-records/fivem-server", "domains/dns-records/minecraft-server"]
---

You can make your TeamSpeak server reachable via your own domain, so users can connect using e.g. `ts.emerald.game` or `emerald.game` instead of an IP address.

> [!TIP]
> **Faster with Connect Server**\
> If your TeamSpeak server runs at EmeraldHost in the same team as your domain, you do not have to enter anything by hand. With **Connect Server** on the **DNS Records** page we create the A record and the SRV record automatically. How this works is explained in [Connect a server to your domain](/tutorials/domains/connect-server-to-domain). You need the steps below if your server runs elsewhere or you want to create the records yourself.

## Requirements

- A domain with EmeraldHost
- The IP address and port of your TeamSpeak server (you can find these in the **dashboard** of your server)

## Connect with subdomain (e.g. ts.emerald.game)

1. **Open DNS records**\
   Open your domain's dashboard and click **DNS Records** in the left sidebar.

2. **Create A record**\
   Click **Create DNS record** and fill in the dialog as follows:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **A Record (IPv4)** |
   | **Name** | `ts` |
   | **Value** | Your server IP address |

   Click **Create**.

   !["Create DNS record" dialog with record type "A Record (IPv4)" (1) and name "ts" with the IP address of the TeamSpeak server as value (2)](images/01-a-eintrag-erstellen.en.webp)

3. **Create SRV record**\
   Click **Create DNS record** again and create an SRV record so TeamSpeak can find the correct port:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **SRV Record** |
   | **Service** | `_ts3` |
   | **Protocol** | **UDP** |
   | **Domain** | `ts` |
   | **Priority** | `0` |
   | **Weight** | `5` |
   | **Port** | Your TeamSpeak server port |
   | **Target** | `ts.emerald.game` |

   Click **Create**. We add the dot at the end of the target automatically.

   !["Create DNS record" dialog with an SRV record for the TeamSpeak server: service "_ts3" (1), protocol UDP, domain "ts", priority 0, weight 5, port 9988 (2) and the target ts.emerald.game (3)](images/02-srv-eintrag-erstellen.en.webp)

4. **Test connection**\
   Wait a few minutes for the DNS changes to take effect, then connect in TeamSpeak using `ts.emerald.game`.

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
   Click **Create DNS record** again and create an SRV record so TeamSpeak can find the correct port:

   | Field | Value |
   |-------|-------|
   | **Record Type** | **SRV Record** |
   | **Service** | `_ts3` |
   | **Protocol** | **UDP** |
   | **Domain** | leave empty |
   | **Priority** | `0` |
   | **Weight** | `5` |
   | **Port** | Your TeamSpeak server port |
   | **Target** | `emerald.game` |

   Click **Create**. We add the dot at the end of the target automatically.

4. **Test connection**\
   Wait a few minutes for the DNS changes to take effect, then connect in TeamSpeak using `emerald.game`.

> [!NOTE]
> DNS changes can take up to 48 hours to propagate worldwide. However, they are usually available within a few minutes.

> [!TIP]
> If your TeamSpeak server uses the default port `9987`, the A record alone is sufficient. The SRV record is only needed if your server uses a different port.
