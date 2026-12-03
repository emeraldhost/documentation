---
slug: "change-resources-and-addons"
language: "en"
title: "How to Change the Resources of Your Root Server and Book Addons"
description: "Change CPU cores, memory, storage and other resources of your root server and book addons"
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
short_title: "Resources and Addons"
sort: 9
related: ["general/billing/upgrade-or-downgrade", "rootserver/windows/windows-hard-drive-expand", "rootserver/dashboard/understand-traffic", "rootserver/dashboard/create-and-restore-backups"]
---

If your root server needs more power or more space, you adjust its resources directly in the dashboard. With **Change Resources** you set e.g. CPU cores, memory and storage. If your package offers **Addons**, you book them in a separate dialog. This guide explains what happens on your server and when it is restarted.

> [!NOTE]
> How price, payment and credit work for an upgrade or downgrade is explained in the general guide [Upgrade or downgrade](/tutorials/general/billing/upgrade-or-downgrade). This guide covers what is specific to root servers.

## Prerequisites

- For **Change Resources** you need the team permission **Change Resources**, for addons the permission **Manage Addons**. By default, both are reserved for the team owner because they cause costs.
- While your server is expired or suspended, both dialogs are not available. Renew it first, see [Renew services](/tutorials/general/billing/renew-services).

## Open Change Resources

You can reach the **Change resources** dialog in several ways:

!["Resource usage" box with CPU, RAM, storage and traffic and the "Change resources" link highlighted](images/01-ressourcen-aendern-oeffnen.en.webp)

- Click the lightning icon **Change Resources** in your server's header.
- Open the **Actions** dropdown and choose **Change Resources**.
- In the **Overview**, click **Change Resources** in the **Resource Usage** box.
- In the **Overview**, click **Change Package** in the **Current Package** box. You only see this box if your server has a package.
- If your storage is almost full, the **Resource Usage** box shows the notice **Your storage space is full!** with the button **Upgrade Storage Space**.

## Adjust resources

1. **Open the dialog**\
   Open the **Change resources** dialog in one of the ways above. You land on the **Configuration** step.

2. **Choose a package or values**\
   If your server has a package, you pick another package here, your current one is marked **Current**. Otherwise you set the values you want one by one. Which resources and levels you can choose, e.g. CPU cores, memory, storage, traffic, backup slots or schedules, depends on your package and is shown in the dialog.

3. **Check the price**\
   At the bottom of the dialog, **Monthly Price** shows the new monthly price and **To Pay** the amount for the remaining runtime. If it gets cheaper, it says **Credit** instead, if the price stays the same, **No Change**. If the change costs something, choose how you want to pay in the **Payment** step.

   !["Change resources" dialog in the "Configuration" step with the packages KOHLE (current) and EISEN (picked) and the price display at the bottom highlighted: "To Pay" for the rest of the term and the "Monthly Price" of €13.99](images/02-ressourcen-konfiguration.en.webp)

4. **Confirm the change**\
   In the **Review** step, check the **Current monthly price**, the **New monthly price** and, for a package change, the **New package**, and confirm the change with **Change resources**.

> [!NOTE]
> If your server has little runtime left, the dialog shows the notice **Please renew first** for more resources. Renew your server first with **Renew server**.

## What happens on your server

Not every change reaches your server in the same way:

| Change | Effect on the server |
| --- | --- |
| CPU cores | The server is restarted. |
| Memory | The server is restarted. |
| More storage | The disk is enlarged and the server is restarted. |
| Less storage | The disk stays as large as before, no restart. |
| Traffic | Only the monthly volume changes, no restart. |
| Backup slots, schedules | Only the number of slots changes, no restart. |

> [!WARNING]
> If you choose fewer backup slots than you currently use, the oldest unlocked backups can be deleted when the change is applied, e.g. when the same change also changes the storage. Lock the backups you want to keep beforehand with **Lock**, see [Create and restore backups](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!WARNING]
> The restart after a change of CPU cores, memory or storage is a hard restart: the server is stopped without a clean shutdown and then started again. Save open work and close important programs before you confirm the change.

### After enlarging the storage

The virtual disk grows, but the partition in the operating system does not always grow automatically. After the restart, check whether your system uses the new space, on Linux e.g. with `df -h`. On Windows you extend drive C: yourself, see [Expand the C: drive](/tutorials/rootserver/windows/windows-hard-drive-expand).

### Reducing the storage

An existing disk is never shrunk. If you choose less storage, your server's drive technically stays as large as before and your data remains unchanged.

## Add backup and schedule slots

For backups and schedules there are shortcuts into the **Change resources** dialog:

| Page | Button |
| --- | --- |
| **Backups** | **Add backup slots** at the top right, only for team owners and only while your package offers more slots |
| **Schedules** | **Book more slots** instead of **Create schedule**, once all slots are used, only for team owners and only while your package offers more slots |

The dialog then opens directly with the matching setting.

## Book addons

Addons are additional services you book on top of your package.

1. **Open addons**\
   Open the **Actions** dropdown and choose **Addons**. If you have already booked addons, you also find them in the **Current Package** box with the **Manage** link. The **Manage Addons** dialog opens.

2. **Select addons**\
   In the **Select Addons** step, choose the addons you want. Each addon shows whether it is **Available**, **Out of Stock** or **Coming Soon**.

3. **Choose the payment**\
   If the change costs something, choose your payment method in the **Payment** step.

4. **Check the review**\
   In the **Review** step, check your selection and click **Update Addons**.

> [!NOTE]
> You only see the **Addons** entry if your package offers addons. The dialog shows which addons exist for your server. Anything not listed there is currently not bookable for your server.

### What the individual addons do

| Addon | Effect |
| --- | --- |
| Traffic | Raises your monthly traffic volume, no restart. Learn more in [Understand traffic volume and throttling](/tutorials/rootserver/dashboard/understand-traffic). |
| Additional IPv4 address | Your server gets another IPv4 address. You then see it on the **Network** page. |
| External storage | An additional, empty disk next to your system disk. See the section below. |
| CPU cores, memory | More power. The dialog points out with **Reboot required** that the server is restarted. |

### External storage

- The additional disk is attached raw. Format and mount it once inside the operating system after it is first attached. Until then, the **Resource Usage** box reminds you of this under **External Storage**.
- It can only grow, not shrink.
- It is not included in your backups by default.
- When the server is reinstalled, it is recreated empty and all data on it is lost.

### Remove addons

> [!CAUTION]
> If you remove an additional IPv4 address or external storage, the address or the disk with all data on it is released permanently. The dialog then shows **Irreversible change** and you have to confirm: **I confirm that the affected resources will be permanently released**. Back up all data you want to keep beforehand.

When removing an IP address, you can also choose **Also remove firewall rules for removed IPs**. Without this option, firewall rules that contain the address are kept. Check them afterwards in [Set up the firewall](/tutorials/rootserver/dashboard/set-up-firewall).

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and include the server ID.
