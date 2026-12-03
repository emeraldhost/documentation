---
slug: "manage-ip-addresses-and-reverse-dns"
language: "en"
title: "How to Manage IP Addresses and Reverse DNS of Your Root Server"
description: "View the IPv4 and IPv6 addresses of your root server and set reverse DNS entries (rDNS) for IPv4 and IPv6"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "IP Addresses and rDNS"
sort: 6
related: ["rootserver/dashboard/set-up-firewall", "domains/manage-dns-records", "domains/about-dns-records", "rootserver/dashboard/overview-and-power"]
---

On the **Network** page of your root server's dashboard you see all IP addresses of your server and set reverse DNS entries for them. You mainly need such an entry if you run your own mail server, because many mail servers check it when receiving mail.

> [!NOTE]
> You need the team permission **Network & rDNS**. While your server is expired, the page is not available. While it is suspended, you cannot change entries.

## What is reverse DNS?

Normally DNS resolves a name to an IP address: an **A record** points e.g. `server.emerald.game` to an IPv4 address, an **AAAA record** to an IPv6 address. **Reverse DNS** (rDNS for short) is the opposite direction: a name belongs to an IP address. This entry is called a **PTR record** and is set by whoever operates the IP address, which is why you set it in the dashboard and not at your domain.

Both directions must match: the name in the PTR record must point back to exactly this IP address via an A or AAAA record. The dashboard checks this when you save.

## View IP addresses

1. **Open the dashboard**\
   Open your root server's dashboard.

2. **Open network**\
   In the left sidebar, click **Network**.

The table shows you:

| Column | Meaning |
| --- | --- |
| **IP address** | The address, labelled IPv4 or IPv6. **Primary** marks your server's main address. |
| **Gateway** | The gateway your server uses to reach the internet. Your server gets this setting automatically. |
| **rDNS** | The current reverse DNS entry. For IPv6 you also see how many further entries exist. |

All IPv4 addresses are listed individually. For IPv6 your server gets a whole network, and the table only shows the network's main address, which ends in `::`.

You cannot change your server's IP addresses, gateway or hostname here. The page is only for viewing and for rDNS.

## Set reverse DNS for IPv4

1. **Create an A record**\
   First, create an A record at your domain that points the desired name to your server's IPv4 address, e.g. `server.emerald.game` to `169.254.169.254`. If your domain is with EmeraldHost, see [Manage DNS records](/tutorials/domains/manage-dns-records) to learn how.

2. **Open the dialog**\
   On the **Network** page, click **Edit rDNS** in the row of the IPv4 address. The **Edit rDNS for IPv4** dialog opens.

   ![Table of the "Network" page with the primary IPv4 address and the IPv6 network, "Edit rDNS" in the IPv4 row is highlighted](images/01-rdns-bearbeiten.en.webp)

3. **Enter the hostname**\
   Under **Hostname (PTR)**, enter the name, e.g. `server.emerald.game`. Only lowercase letters, digits, dots and hyphens are allowed.

   !["Edit rDNS for IPv4" dialog for 169.254.169.254 with server.emerald.game in the highlighted "Hostname (PTR)" field](images/02-rdns-ipv4-hostname.en.webp)

4. **Save**\
   Click **Save**. If everything worked, "The rDNS entry has been saved." appears.

To remove an entry, empty the **Hostname (PTR)** field and save.

## Set reverse DNS for IPv6

With IPv6 you can create entries for several addresses from your network.

1. **Create AAAA records**\
   For each name, create an AAAA record that points to the matching IPv6 address.

2. **Open the dialog**\
   Click **Edit rDNS** in the row of the IPv6 address. The **Edit rDNS for IPv6** dialog opens. The **IPv6 Network** notice tells you the size and address of your network.

3. **Fill in the main address**\
   The first entry belongs to the main address `::`. You cannot change its **IP Address** field or remove the entry, but you can set its **Hostname (PTR)**.

4. **Add more addresses**\
   Click **Add another rDNS address**. Under **IP Address**, after the network shown, enter the last part of the address, the so-called suffix, e.g. `::1`, and below it the name under **Hostname (PTR)**. The suffix must be within your network and may only appear once. Up to 50 entries are possible in total.

   !["Edit rDNS for IPv6" dialog with the "IPv6 Network" note and the main address, with the "Add another rDNS address" button (1) and the new entry with suffix ::1 and the hostname mail.emerald.game (2) highlighted](images/03-rdns-ipv6-weitere-adresse.en.webp)

5. **Save**\
   Click **Save**. If everything worked, "The rDNS entries have been saved." appears.

If you remove a row and save, the entry for that address is deleted. If one suffix is invalid, nothing is saved, not even the other entries.

## If saving does not work

| Message | Cause and solution |
| --- | --- |
| "… does not point to …" | The name does not yet point to this IP address via an A or AAAA record. Create or fix the record. If you have only just created it, wait a few minutes and try again. |
| "Only lowercase letters, digits, dots and hyphens are allowed" | Write the name in lowercase and without spaces, e.g. `server.emerald.game` instead of `Server.Emerald.Game`. This message only exists for IPv6. For IPv4 the dialog stays open without a message, then check the spelling. |
| "Must stay within your … network" | The IPv6 suffix lies outside your network. Check the suffix against the **IPv6 Network** notice. |
| "The rDNS entry could not be saved right now …" | A temporary error. Try again later or open a support ticket. |

> [!TIP]
> After saving, check that the entry is shown in the **rDNS** column. It can take a while until other servers see the new entry.

## Your own mail server

For your own mail server you need outgoing mail in addition to the reverse DNS entry. On root servers it is blocked by default over the TCP ports `25`, `465` and `587` (spam protection). It can be unlocked through a [support ticket](/tutorials/general/create-support-ticket). Learn more in [Set up the firewall](/tutorials/rootserver/dashboard/set-up-firewall).
