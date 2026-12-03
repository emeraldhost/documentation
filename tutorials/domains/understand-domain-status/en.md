---
slug: "understand-domain-status"
language: "en"
title: "How to Read the Overview and Status of Your Domain"
description: "Understand the domain list, the dashboard and the overview of your domain, what each status means and what you can do in it"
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
short_title: "Understand Domain Status"
sort: 3
related: ["domains/register-domain", "domains/renew-domain", "domains/restore-expired-domain", "domains/manage-dns-records"]
---

The **dashboard** of your domain shows at a glance what state it is in, when it expires and what you can currently do with it. This state is called the **status**. This guide shows you where to find each piece of information and what each status means.

## Your domains in the dashboard

![Domain list in the dashboard with the columns Domain, Expires and Status and the menu of a row open with the "View" entry highlighted](images/01-domainliste.en.webp)

Open the dashboard and choose the **Domain** tab at the top. The list shows all domains of the team you are currently working in:

| Column | Meaning |
| --- | --- |
| **Domain** | The name of your domain. |
| **Expires** | When the booked runtime ends. If a domain has expired and can still be restored, this column also shows how long that remains possible, e.g. "Restorable for 20 days". |
| **Status** | The current status, e.g. **Active**. Next to it a notice such as **Confirmation required** or **Switched off** can appear when the owner of the domain has to be confirmed. |

The menu (**…**) at the end of a row takes you to the domain's dashboard with **View**. Depending on the status you also find **Renew** or **Restore** there.

> [!NOTE]
> Domains with the status **Pending deletion**, **Deleted**, **Quarantine** or **Transferred away** disappear from the list. Expired domains stay visible as long as you can still restore them.

## Open the dashboard

1. **Select the domain**\
   Click your domain in the list. Its dashboard opens with the **Overview** page.

2. **Choose an area**\
   In the left sidebar, under **Management**, you find the areas **Overview**, **DNS Records** and **Redirects**. If an entry is greyed out, you are missing the permission for it or the domain currently does not allow changes (see [Read-only](#read-only)).

   ![Sidebar of the domain management with the sections Overview, DNS Records and Redirects highlighted (1) and the card with the domain name for "Switch domain" (2)](images/02-seitenleiste.en.webp)

3. **Open another domain (optional)**\
   Via the card with the domain name at the top of the sidebar you open **Switch domain** and jump straight to another domain.

## The header

![Header bar of the domain management with the status "ACTIVE" (1), the domain ID (2) and the "Renew" button (3)](images/03-kopfzeile.en.webp)

At the very top of every page of the dashboard there is a bar with this information:

- **Status display**\
  **ACTIVE** in green, **EXPIRED** in red, or **SUSPENDED** in red if we have suspended the domain.

- **Domain ID**\
  The number of your domain, e.g. `#123456`. A click copies it. Mention it when you write a support ticket.

- **Renew** or **Restore**\
  With **Renew** you extend the runtime. The button is only active during a period before the expiry date; if you hover over it, a hint shows you from when. If the domain has expired and can be restored, this button reads **Restore** instead.

Next to the domain name, open the **Actions** dropdown:

| Action | What for |
| --- | --- |
| **Renew** / **Restore** | Same as the button in the header. See [Renew a domain](/tutorials/domains/renew-domain) and [Restore an expired domain](/tutorials/domains/restore-expired-domain). |
| **Manage DNS** | Opens the **DNS Records** page. See [Manage DNS records](/tutorials/domains/manage-dns-records). |
| **Redirects** | Opens the **Redirects** page. See [Set up redirects](/tutorials/domains/set-up-redirects). |
| **Edit Nameservers** | Enter your own nameservers. See [Change nameservers and set up DNSSEC](/tutorials/domains/change-nameservers-and-dnssec). |
| **Transfer Domain** | Hand the domain over to another team or another user. See [Transfer a domain to another team](/tutorials/domains/transfer-domain-to-another-team). |

![Open "Actions" dropdown of the domain management (1) with Renew, Manage DNS, Redirects, Edit Nameservers and Transfer Domain](images/04-aktionen-menue.en.webp)

## The overview

### Domain information

!["Domain information" box with the status "Active" highlighted (1), below it Domain, Registered and Expires, and the "Auto-renewal" row in the "Active" state with the stored credit card (2)](images/05-domain-informationen.en.webp)

The **Domain information** box shows:

| Row | Meaning |
| --- | --- |
| **Status** | The exact status of your domain (see the table below). |
| **Domain** | The domain name. A click copies it. |
| **Registered** | Since when the domain has been registered. Hover over it to see the exact date. |
| **Expires** | When the runtime ends. If the domain has expired, the value is shown in red. |
| **Auto-renewal** | Whether the domain is renewed automatically: **Active** or **Inactive**. |

If your domain expires soon, the notice "Your domain is expiring soon! Renew it in time to avoid losing access." appears above. If it has already expired and can still be restored, it says "Your domain has expired." with the remaining time.

### Further boxes

- **Domain contacts**\
  The contact details entered as owner and admin of the domain. Only the team owner sees the details; other members see a notice here. See [Manage domain contacts](/tutorials/domains/manage-domain-contacts).

- **Nameservers**\
  Which nameservers your domain uses. If it says **Default nameservers active**, it uses our nameservers and the DNS records from your dashboard apply. Below it is the **DNSSEC** row.

- **Transfer**\
  Here you get the auth code if you want to move the domain to another provider, and you see the state of the **Transfer lock**. See [Transfer a domain to another provider](/tutorials/domains/transfer-domain-away).

### Notices above the overview

Below the domain name, notices can appear that you should not overlook:

- **Add owner data**: No owner data has been provided for the domain yet. Only after you add it can you manage the domain. Only the team owner can do this.
- **Domain owner confirmation required**: The owner has to confirm their email address by a deadline, otherwise the domain is switched off. See [NIS2 domain owner verification](/tutorials/domains/nis2-domain-verification).
- **Your domain is suspended**: We have suspended the domain. Use **Contact support** to find out more.
- **Transfer pending**: You have handed the domain over to another user who has not accepted yet. With **Cancel Transfer** you withdraw the handover. See [Transfer a domain to another team](/tutorials/domains/transfer-domain-to-another-team).

## All statuses at a glance

| Status | Meaning | What you can do |
| --- | --- | --- |
| **Active** | The domain is running and belongs to you. | Everything: DNS, redirects, nameservers, renewing, transferring. |
| **Registered** | The domain is registered and running. | Same as **Active**. |
| **Registration pending** | We have applied for the domain at the registry. | Wait until it is active. Contacts cannot be changed yet. |
| **Registration failed** | The registry rejected the registration. | Nothing more: the order has failed and the amount is back in your balance. The domain disappears from the list. |
| **Transfer pending** | The domain is moving to us. | Wait until it is active. Contacts cannot be changed yet. |
| **Transfer failed** | The move to us did not work. | Nothing more: the order has failed and the amount is back in your balance. The domain disappears from the list. |
| **Expired** | The runtime has ended. | Read-only. |
| **Redemption possible** | The domain has expired but can still be recovered. | Only **Restore**, before the deadline ends. |
| **Suspended** | The domain is suspended. | Read-only, and contact support. |
| **Pending deletion** | The domain is being deleted. | Read-only. |
| **Deleted** | The domain has been deleted. | Read-only. |
| **Quarantine** | The domain has been deleted and is in quarantine. | Read-only. |
| **Transferred away** | The domain is now with another provider. | Its dashboard can no longer be opened. |

<a name="read-only"></a>

### Read-only

"Read-only" means: you see the domain but cannot change anything. **DNS Records** and **Redirects** are greyed out in the sidebar, and nameservers, contacts, renewing and fetching the auth code are not possible either. If you try anyway, the message "This domain is expired or in redemption. Changes are currently not possible." appears.

For a suspended domain all pages stay readable, but every change is refused until the suspension is lifted.

> [!WARNING]
> When the restore deadline ends, the domain is deleted for good. How to recover an expired domain in time is explained in [Restore an expired domain](/tutorials/domains/restore-expired-domain).

## Team permissions

What a team member may do in a domain's dashboard is set by their role:

| Permission | Allows |
| --- | --- |
| **Open Domain** | Open the domain's dashboard. |
| **DNS Records** | Create, change and delete DNS records and connect servers. |
| **Redirects** | Create, change and delete redirects. |
| **Nameservers** | Change nameservers and DNSSEC. |
| **Retrieve Auth Code for Provider Transfer** | Fetch the auth code. Team owner only. |
| **Transfer Domain** | Hand the domain over to another team or another user. Team owner only. |
| **Renew Servers & Domains** | Renewing, auto-renewal and restoring. Team owner only. |

How to adjust roles is explained in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
