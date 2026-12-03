---
slug: "dashboard-overview"
language: "en"
title: "How to Find Your Way Around the EmeraldHost Dashboard"
description: "The start page, product list, quick actions, sidebar and team selection of the EmeraldHost dashboard at a glance"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Dashboard Overview"
sort: 2
related: ["general/account/manage-profile-and-billing-details", "general/account/manage-notifications", "general/teams/create-and-switch-teams", "general/billing/renew-services"]
---

The **Dashboard** is your customer area at EmeraldHost. Here you see all game servers, VPS, TeamSpeak servers and domains of your team, open their dashboards and reach your account, invoices and support. This guide shows you where to find what.

> [!NOTE]
> You can only use the dashboard after you have confirmed your email address. You can find out how under [Create an account and sign in](/tutorials/general/account/create-account-and-sign-in).

## Open the start page

Click **Dashboard** in the left sidebar. At the top it says "Welcome to the dashboard! Here you find an overview of all your active products."

![Expanded dashboard sidebar with the "Dashboard" entry highlighted](images/01-seitenleiste-dashboard.en.webp)

Below that you find, among others:

- Notices, e.g. "You have 1 new support reply" with the **Go to ticket** button, or an **Incoming server transfer** with **Accept** and **Decline**.
- Your products in tabs, with search, filters and a view switch.
- The **Getting started with EmeraldHost** checklist and the **Discover** section.

## Find your products

Your products are spread over four tabs: **Game server**, **VPS**, **TeamSpeak** and **Domain**. The number next to each tab shows how many products you have there. On a phone you pick the section from a select field instead of tabs.

1. **Choose a tab**\
   Click the tab of the product you are looking for.

   ![Tabs of the product list on the dashboard with the "Game server" tab highlighted (1), below it the "Search..." search field highlighted (2) and on the right the view and filter icons](images/01-produkte-tab-und-suche.en.webp)

2. **Search**\
   Type part of the name into the **Search...** field. The search only looks at the display name of your servers, for domains at the domain name.

3. **Open the product**\
   Click the card or the row of the product. Its dashboard opens.

If you have no product in a section yet, you see a button such as **Rent a game server**, **Rent a VPS**, **Rent a TeamSpeak server** or **Register a domain** there. [Order a server](/tutorials/general/billing/order-a-server) explains how an order works.

> [!TIP]
> While a new order is still being set up, you see a placeholder in the list. As soon as the server is ready, it appears there with its status.

### View and filters

Above the list on the right, the two icons switch between the card view and the list view. Domains are always shown as a list.

With the **Filters** icon next to it you decide how the list looks:

![Open "Filters" menu (icon highlighted) above the product list on the right, with the fields Default tab, Status, Sort by and Date](images/04-ansicht-und-filter.en.webp)

| Setting | Options |
| --- | --- |
| **Default tab** | **Automatic (most used)**, **Last used** or a fixed tab that opens when you open the dashboard |
| **Status** | **No status sorting**, **Online first**, **Offline first** (not for domains) |
| **Sort by** | **Name (A-Z)**, **Name (Z-A)**, **Product (A-Z)**, **Product (Z-A)** (product not for domains) |
| **Date** | By expiry date or creation date, each in both directions |

If one of these settings differs from the default, **Reset** returns them to their initial state.

> [!NOTE]
> Your browser remembers the view and filters, not your account. On another device or in another browser you see the default view again.

## Use quick actions

For the most common tasks you don't need to open a server's dashboard. Every card and every row has a three-dot menu (**Actions**) on the right.

![Gameserver tile with the "Actions" menu (three dots, highlighted) open on a running server, showing View, Stop, Restart, Change display name and Renew](images/02-schnellaktionen-menue.en.webp)

| Action | What happens |
| --- | --- |
| **View** | Opens the server's dashboard |
| **Start**, **Stop**, **Restart** | Controls the server. The dashboard asks for confirmation before stopping and restarting. |
| **Change Display Name** | Changes the name you see the server under in the dashboard |
| **Renew** | Opens the renewal of the server |
| **Convert now** | Appears for a trial server instead of **Renew** and takes it over as a regular server |

Which entries you see depends on the server's state and on your rights in the team:

- **Start**, **Stop** and **Restart** need the team permission **Start & Stop**.
- **Change Display Name** needs the team permission **Change Display Name** and is missing for expired or suspended servers.
- **Renew** is only shown to the team owner. The **Renew Servers & Domains** permission cannot be given to any other role.

You can find more under [Renew services](/tutorials/general/billing/renew-services), [Trial server](/tutorials/general/billing/trial-server) and [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Sidebar and header

The left sidebar takes you to every area that does not belong to a single product:

| Entry | Content |
| --- | --- |
| **Dashboard** | Start page with your products |
| **Recharge Balance** | Opens the dialog for topping up your balance, see [Top up balance](/tutorials/general/billing/top-up-balance) |
| **My Teams** | Your teams, members and invitations, see [Create and switch teams](/tutorials/general/teams/create-and-switch-teams) |
| **Affiliates** | The affiliate program, see [Use the affiliate program](/tutorials/general/account/use-partner-program) |
| **Donations** | Your donation page, see [Receive donations](/tutorials/general/billing/receive-donations) |
| **My gifts** | Only shown if you have gifts from a promotion calendar: open, redeemed and expired codes, see [Manage gifts](/tutorials/general/account/my-gifts) |
| **Invoices** | Payments and invoices, see [Download invoices](/tutorials/general/billing/download-invoices) |
| **Support** | Your support tickets, see [Create a support ticket](/tutorials/general/create-support-ticket) |
| **Create Ticket** | New support ticket |
| **Community Discord** | Our Discord server |

You only see **Support** with the team permission **View Tickets** or **Create Tickets**, and **Create Ticket** only with **Create Tickets**. A number next to **Support** shows in how many tickets our support team is waiting for your reply.

At the top right of the header you find:

- The bell with the **Notifications** and **News** tabs. More on this under [Manage notifications](/tutorials/general/account/manage-notifications).
- **Team Activity**: if your team has other members, you see here who is **Active**, **Away** or **Offline**.
- Your avatar: a click opens a menu with **Account**, **My Teams**, **Recharge Balance**, **Redeem Gift Card** and **Logout**.

Under **Account** you manage your profile, security, billing data, notifications and more. [Manage profile and billing details](/tutorials/general/account/manage-profile-and-billing-details) explains how.

At the bottom of the sidebar, the **Your feedback matters** card invites you to tell us what you think. The **How do you like the new dashboard?** card on the start page does the same. Both open the same dialog with **Give feedback**, see [Give feedback](/tutorials/general/account/give-feedback).

### The "Support session active" notice

If you see the **Support session active** notice at the top of the dashboard, our support team is currently working in your account and has locked some or all servers for it. A badge next to it shows how many servers are locked. You can view locked servers but not change them. All locks end when the session ends. The **Support session in your account** section in [Create a support ticket](/tutorials/general/create-support-ticket) explains what each badge means.

## Switch teams

Everything you see in the dashboard belongs to your current team. A team is a group of users who share servers and domains. Every account has its own personal team.

On a computer you see the name of your current team at the top of the left sidebar. If you belong to several teams, switch like this:

1. **Open the team selection**\
   Click the name of your current team at the top of the sidebar. On a phone, open the menu behind your avatar instead.

   ![Sidebar with the team selection open, the name of the current team at the top of the sidebar highlighted](images/01-team-auswahl-oeffnen.en.webp)

2. **Choose a team**\
   Click the team you want. If you have many teams, the **Search team** field helps.

3. **Check the switch**\
   The message **Team switched** appears. The start page now shows the products of the new team.

> [!NOTE]
> If you switch teams in another browser tab or on another device, the dashboard follows here. If you open a link to a server of another team, the dashboard switches to that team automatically and shows "This page belongs to the team …, so you are working there now."

## Checklist and Discover

Below your products, the **Getting started with EmeraldHost** checklist helps with your first steps, e.g. **Set your birthdate**, **Enable 2FA or a passkey** or **Complete your billing address**. A click on a step's button takes you straight to the matching page. **Hide step** hides a step you don't want to do.

!["Getting started with EmeraldHost" checklist with the "Add" button of the "Set your birthdate" step highlighted; the X next to it hides a step](images/03-checkliste-dein-start.en.webp)

The **Discover** section shows current promotions, the affiliate program, credit to give as a gift, your donation page and our Community Discord.

## Next steps

- [Manage profile and billing details](/tutorials/general/account/manage-profile-and-billing-details)
- [Set up two-factor authentication](/tutorials/general/account/set-up-two-factor-authentication)
- [Manage notifications](/tutorials/general/account/manage-notifications)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
