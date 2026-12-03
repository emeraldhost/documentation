---
slug: "manage-dns-records"
language: "en"
title: "How to Manage the DNS Records of Your Domain"
description: "Create, edit and delete the DNS records of your domain: every record type, its fields, the TTL and typical error messages"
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
short_title: "Manage DNS Records"
sort: 4
related: ["domains/about-dns-records", "domains/connect-server-to-domain", "domains/set-up-redirects", "domains/change-nameservers-and-dnssec"]
---

On the **DNS Records** page you decide where your domain points: to which server, which mail server or which other service. A DNS record is a line in the zone of your domain, e.g. "`www` points to the IP address `169.254.169.254`". What the individual types mean is also explained in [DNS Records](/tutorials/domains/about-dns-records).

## Prerequisites

- The team permission **DNS Records**.
- Your domain is not expired and not in redemption (then the page is greyed out) and not suspended (then you see the records but cannot change anything). More on this in [Understand the domain overview and status](/tutorials/domains/understand-domain-status).

> [!NOTE]
> The records on this page only apply while your domain uses our nameservers. You can see this in the **Overview** in the **Nameservers** box by **Default nameservers active**. If you have entered your own nameservers, you maintain your DNS records with the provider of those nameservers.

## Open DNS records

![Sidebar of the domain management with the "DNS Records" entry highlighted](images/01-dns-eintraege-oeffnen.en.webp)

You can reach the page in two ways:

- Open your domain's dashboard and click **DNS Records** in the left sidebar.
- In the dashboard, open the **Actions** dropdown and choose **Manage DNS**.

The table shows all records of your domain:

| Column | Meaning |
| --- | --- |
| **Type** | The record type, e.g. `A` or `MX`. |
| **Name** | The name the record applies to. `@` stands for the domain itself. |
| **Value** | Where the record points, e.g. an IP address. |
| **Priority** | Only filled for MX records. |
| **TTL** | How long other servers may cache the record, in seconds, e.g. `3600s`. |
| **Connected with** | Whether the record belongs to a server or a redirect. A click on the server name opens its dashboard. **Redirect (Auto-managed)** means that a redirect created the record. |

Use the field **Search DNS records...** to filter the list by name, type or value.

## Create a DNS record

1. **Open the dialog**\
   Click **Create DNS record** at the top right. If your domain has no records yet, you find the button in the middle of the empty list. The **Create DNS Record** dialog opens.

   ![DNS records of a domain with the "Create DNS record" button highlighted](images/02-dns-eintrag-erstellen.en.webp)

2. **Choose the record type**\
   Under **Record Type**, choose the type, e.g. **A Record (IPv4)**. The fields below adapt to the type.

   !["Create DNS Record" dialog with record type "A Record (IPv4)" (1), the fields Name "www", Value 169.254.169.254 and TTL 3600 (2) and the "Create" button (3)](images/03-record-typ-und-felder.en.webp)

3. **Fill in the fields**\
   Enter name, value and TTL. Which fields each type has is shown in the table below.

4. **Save the record**\
   Click **Create**. The message "DNS record created. Changes can take up to 48 hours." appears. The record shows up in the list right away. It can take a while until all servers on the internet know it.

> [!TIP]
> If you want to connect a game server, root server or TeamSpeak server to your domain, you do not have to create the records by hand. **Connect Server** does it for you, see [Connect a server to your domain](/tutorials/domains/connect-server-to-domain).

## Record types and their fields

In the selection the types are named in English, e.g. **A Record (IPv4)** or **MX Record**.

| Type | What for | Fields |
| --- | --- | --- |
| **A** | Points to an IPv4 address, e.g. `169.254.169.254`. | **Name**, **Value**, **TTL** |
| **AAAA** | Points to an IPv6 address, e.g. `2001:db8::1`. | **Name**, **Value**, **TTL** |
| **CNAME** | Makes a name an alias of another name, e.g. `www` to `emerald.game`. | **Name**, **Target Domain**, **TTL** |
| **ALIAS** | Like CNAME, but also allowed for the domain itself (`@`). | **Name**, **Target Domain**, **TTL** |
| **MX** | Sets which mail server accepts emails for your domain. | **Domain**, **Mail Server**, **Priority**, **TTL** |
| **TXT** | Free text, e.g. for SPF, DKIM or verifying your domain with another service. | **Name**, **TTL**, **Value** |
| **SRV** | Tells a program on which port and on which server a service runs, e.g. a Minecraft or TeamSpeak server. | **Service**, **Protocol**, **Domain**, **Priority**, **Weight**, **Port**, **TTL**, **Target** |
| **NS** | Delegates a subdomain to other nameservers. | **Name**, **Value**, **TTL** |
| **PTR** | Points from a name to a hostname (reverse record). | **Name**, **Value**, **TTL** |
| **CAA** | Sets which certificate authorities may issue SSL certificates for your domain. | **Name**, **Value**, **TTL** |

### The name field

- `@` stands for the domain itself, e.g. `emerald.game`. If you leave the field empty, it also becomes `@`.
- For a subdomain you only enter the front part, e.g. `www` for `www.emerald.game` or `mail.sub` for `mail.sub.emerald.game`.
- `*` is a placeholder (wildcard) for all subdomains that do not have a record of their own.
- Letters, digits, hyphens and underscores are allowed, e.g. `_dmarc` or `selector._domainkey`. Each part between two dots may be at most 63 characters long.

If you accidentally paste the full name, e.g. `_dmarc.emerald.game`, we shorten it to `_dmarc` automatically.

### The TTL

The TTL (time to live) tells other servers how many seconds they may remember a record before asking again. Values from `300` (5 minutes) to `604800` (7 days) are allowed. The dialog prefills `3600` (1 hour).

> [!TIP]
> If you are planning a move, e.g. to a new server, set the record's TTL to `300` some time beforehand. The new address then takes effect faster after the change.

### Details of individual types

- **MX**: Under **Priority** you enter a number from `0` to `65535`. The lower the number, the earlier the mail server is used.
- **CNAME**, **ALIAS**, **MX**, **SRV**, **NS** and **PTR**: we automatically save target hostnames with a dot at the end, e.g. `mail.emerald.game.`. You do not have to type the dot yourself.
- **TXT**: The value may be up to 2048 characters long, so long DKIM keys fit as well. You do not need quotes around the value; we remove them when saving.
- **CAA**: The value has the form `0 issue "letsencrypt.org"`. The tags `issue`, `issuewild` and `iodef` are allowed.
- **SRV**: Under **Service** you enter the service with an underscore, e.g. `_minecraft`; under **Protocol** you choose **TCP**, **UDP** or **TLS**. The field **Domain** takes the subdomain the record should apply to, e.g. `play`; for the domain itself you leave it empty. **Priority**, **Weight** and **Port** are numbers from `0` to `65535`. **Target** is the hostname the service runs on. Under **Preview:** you see the finished record.

  ![SRV record for a Minecraft server in the "Create DNS Record" dialog: service "_minecraft" (1), protocol TCP, domain "play", port 25565 and the highlighted preview of the finished record (2)](images/04-srv-eintrag-vorschau.en.webp)

**Example SRV record for a Minecraft server**

| Field | Value |
| --- | --- |
| **Service** | `_minecraft` |
| **Protocol** | **TCP** |
| **Domain** | `play` |
| **Priority** | `0` |
| **Weight** | `5` |
| **Port** | The port of your server |
| **Target** | `play.emerald.game` |

## Rules checked when saving

| Message or situation | What it means |
| --- | --- |
| Invalid IP format for A record or AAAA record | An A record needs an IPv4 address, an AAAA record an IPv6 address. |
| Invalid CNAME record | The target is not a valid hostname, or you tried to create a CNAME for `@`. For the domain itself, use **ALIAS**. |
| "Other records already exist under this name. A CNAME record has to stand alone …" | A CNAME may not sit next to other records with the same name. Delete the other records or choose a different name. |
| "A CNAME record already exists under this name …" | No further record with the same name is possible next to a CNAME. |
| "A redirect already exists for this subdomain …" | There is a redirect for this name. It occupies the name for A, AAAA, CNAME and ALIAS. |
| TTL outside the allowed range | The TTL is not between `300` and `604800`. |
| Invalid name | The name contains characters other than letters, digits, hyphens and underscores. |

## Edit a DNS record

1. **Open the record**\
   Click the row of the record in the table, or open the menu (**…**) on the right and choose **Edit**. The **Edit DNS Record** dialog opens.

   ![DNS table with the menu of the A record "mc" open and the "Edit" entry highlighted; "Delete" is below it](images/05-eintrag-bearbeiten-menue.en.webp)

2. **Change the values**\
   Change name, value or TTL.

3. **Save the change**\
   Click **Update**. The button only becomes active once you have changed something.

> [!IMPORTANT]
> The **Record Type** selection in the **Edit DNS Record** dialog does not change the type; the record is always saved with its previous type. If you want to turn an A record into a CNAME, for example, delete the old record and create a new one.

## Delete a DNS record

1. **Open the menu**\
   In the row of the record, open the menu (**…**) and choose **Delete**.

2. **Confirm the deletion**\
   The **Delete DNS Record** dialog shows the name of the record once more. Click **Delete** to remove it, or **Cancel**.

   !["Delete DNS Record" dialog with the A record "mc" and the "Delete" button highlighted](images/06-eintrag-loeschen-bestaetigen.en.webp)

> [!WARNING]
> This action cannot be undone. If you delete a record that your website, your emails or your server need, the service is no longer reachable at that address. Note the value beforehand so you can create the record again if needed.

## Next steps

- [Connect a server to your domain](/tutorials/domains/connect-server-to-domain)
- [Set up redirects](/tutorials/domains/set-up-redirects)
- [Change nameservers and set up DNSSEC](/tutorials/domains/change-nameservers-and-dnssec)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
