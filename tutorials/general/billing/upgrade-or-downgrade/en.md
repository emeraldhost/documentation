---
slug: "upgrade-or-downgrade"
language: "en"
title: "How to Change the Resources of Your Server With an Upgrade or Downgrade"
description: "Change the resources of a game server, root server or TeamSpeak server, pay the difference or with runtime and understand credits"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Upgrade or Downgrade"
sort: 8
related: ["gameserver/change-resources", "gameserver/change-performance-class", "general/billing/renew-services", "general/billing/top-up-balance"]
---

With **Change Resources** you adjust the equipment of a running server. More resources is called an upgrade, fewer resources a downgrade. For an upgrade you only pay the difference for the remaining runtime, for a downgrade we credit the difference to your balance. This works for game servers, root servers and TeamSpeak servers.

> [!TIP]
> To learn step by step how to set RAM, storage and the slots for backups, databases and instances on a game server, see [Change Resources](/tutorials/gameserver/change-resources). This guide covers price, payment and limits that apply to all products.

## Prerequisites

- You are the **owner of the team** the server belongs to. Changing resources can cause costs, so only the team owner may do it. Other members see the notice "Only the team owner can do this" in the dialog.
- Your server has not expired. You can reactivate an expired game server or TeamSpeak server with a new configuration while renewing, see [What happens when a server expires?](/tutorials/general/billing/expiry-and-deletion).
- The server is not a trial server. For a trial server you choose the equipment when you [convert it into a regular server](/tutorials/general/billing/trial-server).
- No other resource change, class switch or renewal with a new configuration is running for this server. Only one change can run at a time.

## Open Change Resources

For all three products you reach the **Change resources** dialog from your server's dashboard:

!["Resource usage" box on the overview of a gameserver with the "Change resources" link highlighted](images/01-ressourcen-aendern-oeffnen.en.webp)

- Click the **Change Resources** icon in the header.
- Open the **Actions** dropdown (game server) or the **More** dropdown (root server and TeamSpeak server) in the header and choose **Change Resources**.
- In the **Overview**, click **Change resources** in the resource usage box.

On a game server, the **Add backup slots**, **Add database slots** and **Add instance slots** buttons on the respective pages open the dialog as well.

## What you can change

| Product | What you set in the Configuration step |
| --- | --- |
| Game server | RAM, storage and the slots for backups, databases and instances, depending on the game |
| Root server | A package or individual resources, depending on the product. For packages you see your **Current Package** and pick a new one with **Select** |
| TeamSpeak server | The number of slots, meaning how many users can be connected at the same time |

The dialog shows you which levels exist for your server and what they cost. You do not switch the performance class of a game server here but with **Switch class**, see [Change Performance Class](/tutorials/gameserver/change-performance-class). Extensions such as additional CPU cores are booked as addons, via **Manage addons** on a game server and via **Addons** on a root server or TeamSpeak server.

## Do an upgrade

1. **Open the dialog**\
   Open **Change Resources**. You start in the **Configuration** step.

2. **Raise the resources**\
   Set the values you want. At the bottom of the dialog, **To Pay** shows the amount for the remaining runtime and **Monthly Price** the new monthly price. Click **Next**.

   !["Configuration" step in the "Change resources" dialog with the memory raised from 4 to 8 GB (1), below it "To Pay" €12.00 and "Monthly Price" €12.00 (2) and the "Next" button (3)](images/02-ressourcen-erhoehen.en.webp)

3. **Choose how to pay**\
   In the **Payment** step you choose between two options:

   | Option | What happens |
   | --- | --- |
   | **Pay the difference now** | You pay the difference once, for the days your server still runs. The expiry date stays the same. |
   | **Pay with runtime** | You pay nothing. Your server runs shorter instead, and the dialog tells you the new expiry date and how many days you lose. |

   With **Pay the difference now** you choose below whether to pay with balance or a payment method. If you have a voucher code for upgrades, click **Do you have a voucher code?**, enter it and click **Apply**. If the step says that we need your full name and address for the invoice, click **Complete payment data** and save your details. Only then can you continue. Click **Next**.

   !["Payment" step with the options "Pay the difference now" for €12.00 and "Pay with runtime" with the new expiry date and 30 days less runtime (1), the "Do you have a voucher code?" link and the balance and payment methods below (2)](images/03-bezahlart-waehlen.en.webp)

4. **Check the review**\
   In the **Review** step you compare **Current monthly price** and **New monthly price** and see the **Payment method** and the amount under **To Pay Today**.

   !["Review" step with "Current monthly price" €6.00 and "New monthly price" €12.00 (1), the payment method balance, the amount under "To Pay Today" (2) and the "Change resources" button (3)](images/04-uebersicht-pruefen.en.webp)

5. **Confirm the change**\
   Click **Change resources**. If you do not pay entirely with balance, we forward you to our payment provider. Afterwards you see "Your resource change has started. We are now updating your server."

> [!NOTE]
> An upgrade needs a minimum remaining runtime on your server. If it is too short, the dialog shows **Please renew first** with the number of days needed and the **Renew server** button. Renew first in that case, see [Renew your server](/tutorials/general/billing/renew-services). The same limit applies to **Pay with runtime**: if too little runtime would be left afterwards, it says "Not possible here".

You can only redeem a voucher code when you pay something, so not together with **Pay with runtime**. If a code does not apply to resource changes, the dialog says "This voucher code does not apply to this change."

## Do a downgrade

1. **Open the dialog**\
   Open **Change Resources**. You start in the **Configuration** step.

2. **Lower the resources**\
   Set the lower values. At the bottom of the dialog, **Credit** shows the amount you get back for the remaining runtime. Click **Next**.

3. **Check the review**\
   A downgrade does not need a **Payment** step. The **Review** says "We add the difference to your balance right away".

4. **Confirm the change**\
   Click **Change resources**.

> [!IMPORTANT]
> The credit goes to your account balance, not back to your card or bank account. You can use it for renewals and new orders. In total we never credit more for a server than you paid for it, for example if you bought it with a discount.

## Limits when reducing

To keep your server working after a downgrade, some values cannot be lowered freely. The dialog locks the levels that are too small and tells you why:

| Notice in the dialog | Meaning |
| --- | --- |
| "Not below … right now" | Your server already uses that much storage. Delete files first, for example old worlds you no longer need. |
| "Not fewer than … slots right now" | You have more backups stored than the smaller level allows. Delete backups first. |
| "Not fewer than … instances right now" / "Not fewer than … databases right now" | Delete instances or databases first. |
| "Reducing is not possible right now" | We could not measure the usage right now. Keeping or increasing still works. Try again later. |
| "The storage of this server cannot be reduced." | A smaller storage is not possible for this server at all. |

On a root server, the installed operating system may also need a minimum configuration. In that case, switch to a suitable operating system first.

## What happens after the change

- **All products:** as the dialog's review says, the new configuration is applied immediately.
- **Root server:** if CPU cores or RAM change or the storage grows, we restart your root server in the process. A smaller storage does not trigger a restart.
- For some root server packages you can tick **Don't upgrade storage** during an upgrade. You then keep your current storage size and can switch back to a smaller package more easily later. You still pay the full price of the new package.
- From now on, the new monthly price also applies to all further renewals and to auto-renewal.

> [!WARNING]
> On a root server, the restart interrupts running connections and services. Plan the change for a time when nobody depends on the server.

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard. To learn how to add balance, see [Top up balance](/tutorials/general/billing/top-up-balance).
