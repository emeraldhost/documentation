---
slug: "create-support-ticket"
language: "en"
title: "How to Create and Manage a Support Ticket"
description: "Create a support ticket with the right category, a linked server and attachments, then reply, share and close it"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Create Support Ticket"
sort: 2
related: ["general/teams/manage-roles-and-permissions", "general/teams/create-and-switch-teams", "general/account/manage-notifications"]
---

If you get stuck, you write to our support through a **support ticket**. A ticket is a conversation with our team that stays saved in the dashboard. Here you learn how to create a ticket so we can help you quickly, and how to manage it afterwards.

## Prerequisites

A ticket is created in your current team. You see your own tickets in every team, and tickets of other members only when they are shared with the team. As the owner of a team, you can always create tickets. As a member, you need these permissions:

| Permission | What for |
| --- | --- |
| **Create Tickets** | Create new tickets. Without this permission, **Create Ticket** is missing from the sidebar. |
| **View Tickets** | View your own tickets and those shared with the team. |
| **Reply & Close** | Reply to tickets and close or reopen your own tickets. |

If you have neither **View Tickets** nor **Create Tickets**, you do not see the **Support** entry in the sidebar. You learn how permissions are assigned in [Manage roles and permissions in a team](/tutorials/general/teams/manage-roles-and-permissions).

## Create a ticket

1. **Open the form**\
   In the left sidebar, click **Create Ticket** under **Help**. Alternatively, open **Support** and click **Create Ticket** there.

2. **Select a category**\
   Under **Select a category**, pick the topic that fits best. The form shows a short description for each category.

   ![Ticket form with the "Select a category" picker, the "Technical issue" category highlighted and its description below](images/02-kategorie-waehlen.en.webp)

3. **Link a product (if offered)**\
   Under **Choose a product**, select the server or domain your request is about. This way we see right away which service you mean. Which products you can choose depends on the category, see the table below. Suspended services are marked **Suspended**.

   ![Ticket form with the "Choose a product" picker open, the search "Web" and the VPS Webserver highlighted in the list](images/03-produkt-verknuepfen.en.webp)

4. **Link a payment (billing only)**\
   In the category for invoices and payments, you can also select a payment or donation under **Choose a transaction**. You can attach at most 10 records to a ticket in total.

5. **Enter a subject**\
   Sum up your request in a few words under **Subject** (up to 255 characters). If guides match your subject, the form shows them under **This might already help**.

6. **Write your message**\
   Describe your request as precisely as possible under **Describe your issue**.

7. **Attach files (optional)**\
   Click the round plus button (**+**) at the bottom left of the form or drag files directly onto the form.

8. **Submit the ticket**\
   Click **Submit Ticket**.

   ![Bottom of the ticket form with the round plus button for attaching files (1) and the "Submit Ticket" button (2)](images/07-dateien-anhaengen-und-absenden.en.webp)

These categories are available:

| Category | What for | Can be linked |
| --- | --- | --- |
| General inquiry | Anything that does not fit another category, e.g. questions about your team | Servers and domains |
| Technical issue | Your game server, VPS or TeamSpeak is not working the way it should | Servers |
| Domains | Transfers, the auth code or a DNS record that will not take effect | Domains |
| Orders | Book something new or upgrade your product | Servers and domains |
| Billing | Invoices, payments and balance | Servers, domains, payments and donations |
| Account | Two-factor authentication, changing your email address or deleting your account | Nothing |

> [!TIP]
> **How we can help you fastest**\
> Tell us in your message what you did, what happened and what you expected instead. Copy error messages word for word and, for server problems, attach a screenshot or the log file.

### Allowed files

Each file can be up to 20 MB. You can attach these formats:

| Kind | File extensions |
| --- | --- |
| Logs and configurations | `.log`, `.txt`, `.json`, `.yml`, `.yaml`, `.cfg`, `.ini`, `.properties` |
| Images | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` |
| Documents and videos | `.pdf`, `.mp4` |

The form refuses other formats with the notice **Unsupported file type**. So do not pack files into an archive, attach them one by one instead.

> [!WARNING]
> Do not attach passwords, credentials or private keys, and do not write them into the message either.

## Share a ticket with your team

With the **Visible to my team** switch you share a ticket with your current team. Members with the **View Tickets** permission can then read it, and with **Reply & Close** they can reply as well. Notifications still go to you only.

You find the switch in the form when creating the ticket and later in the ticket's details: click the icon with the sliders in the top right there, and the **Settings** open with the switch. Only the person who created the ticket can turn it on or off. Closing and reopening also stays with you.

![Ticket details with the sliders icon (1), below it the open "Settings" with the "Visible to my team" switch (2)](images/01-fuer-mein-team-sichtbar.en.webp)

> [!IMPORTANT]
> Payments and donations are personal to you. If you share a ticket with payments attached, your team members see the amount, kind and date of these records.

## View tickets and reply

1. **Open Support**\
   In the left sidebar, click **Support** under **Help**. A number on the entry shows how many tickets are waiting for your reply.

2. **Find the ticket**\
   Filter the list with **Open**, **Closed** and **All**. More filters appear with the icon with the sliders next to the search field (**Show and hide filters**): with **Waiting for your reply** you only see tickets where we are waiting for you. You can also filter by category (**All departments**) and by service (**All servers and domains**).

   ![Ticket list with the "Open", "Closed" and "All" filters (1), the expanded filter area with "All departments" and "All servers and domains" and the "Waiting for your reply" filter (2)](images/02-ticket-finden.en.webp)

3. **Write a reply**\
   Open the ticket, write your message in the reply box below the conversation and attach more files with the round plus button (**+**) if needed.

4. **Send the reply**\
   Click **Submit reply**.

   ![Reply box below a ticket with a written reply, the round plus button for attaching files (1) and the "Submit reply" button (2)](images/03-antwort-schreiben.en.webp)

When we have replied, a notice with **Go to ticket** also appears on the dashboard start page. If a shared ticket shows the notice "You can read this ticket but cannot reply to it.", you lack the **Reply & Close** permission.

### Ticket status

| Status | Meaning |
| --- | --- |
| **New** | Your ticket has arrived and is waiting for the first reply. |
| **In Progress** | We are working on your request. |
| **New support reply** | We have replied and are waiting for your response. |
| **On Hold** | We are waiting for a response from outside. There is nothing you need to do. |
| **Closed** | The ticket is finished. |

## Close or reopen a ticket

Once your request is solved, close the ticket in its details with **Close ticket**. If you need help after all, reopen it there with **Reopen ticket**. In a closed ticket you can only reply again after reopening it.

![Ticket details with the "Close ticket" button highlighted](images/01-ticket-schliessen.en.webp)

Only the person who created the ticket and holds the **Reply & Close** permission can close and reopen it.

### Automatically closed tickets

When a ticket shows **New support reply**, we are waiting for your response. If there is no reaction within a certain time, we close the ticket automatically. This is how you recognize it:

- The ticket's thread shows a system message: "This ticket was closed automatically because there was no response for … days." The message names the exact number of days.
- The notification **Ticket closed automatically** appears in the bell unless you have switched it off in your notification settings. We do not send an email for it.

If your request is not solved yet, reopen the ticket with **Reopen ticket** and reply in it, or create a new ticket. Tickets with a different status, e.g. **New** or **In Progress**, do not close automatically.

## Support session in your account

Sometimes our support team works directly in your account and locks some or all servers so that nothing overlaps. While such a lock is active, the dashboard shows a **Support session active** notice at the top with the text "Our support team is currently working on your account". A badge next to it shows what is locked:

| Badge | Meaning |
| --- | --- |
| **1 server locked** or e.g. **3 servers locked** | You cannot change these servers during the session. Everything else works as usual. |
| **All servers locked** | You cannot make any changes during the session. |

You can still view your servers while they are locked. If the session runs for a limited time, the notice shows the remaining time next to it. When the session ends, the message **Support session ended** appears with the text "All restrictions have been lifted". All locks end with the session.

## More help

In the **Support** area and in the ticket form, **More help** gives you links to the **Guides**, the **Status Page** and the **Community Discord**. The [status page](https://status.emeraldhost.de/) shows whether an outage or maintenance is currently in progress. It is worth checking before opening a ticket if your server is suddenly unreachable.

> [!TIP]
> Many questions are already answered in our guides, e.g. [Create and switch teams and invite members](/tutorials/general/teams/create-and-switch-teams).
