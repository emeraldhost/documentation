---
slug: "delete-account-and-export-data"
language: "en"
title: "How to Export Your Data and Delete Your Account"
description: "Request an export of your stored data and permanently delete your EmeraldHost account, including all preconditions"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Delete Account and Export Data"
sort: 15
related: ["general/account/manage-profile-and-billing-details", "general/billing/download-invoices", "general/billing/expiry-and-deletion", "general/teams/transfer-services"]
---

With the **GDPR Export** you request a file with all data we have stored for your account. Under **Delete Account** you permanently delete your EmeraldHost account. This guide shows you both processes and what you need to take care of before a deletion.

## Export your data

The export contains this data:

| Area | Content |
| --- | --- |
| **Account data** | Name, email, address, payment data and profile settings |
| **Transactions** | Complete payment history, invoices and credits |
| **Orders** | Order history with purchased products and configurations |
| **Support tickets** | Your support requests and conversations with our team |
| **Activity log** | Logins, security changes and all account actions |
| **Domain contacts** | Owner information and technical contacts for your domains |

Names of our staff in support tickets are anonymized in the export.

1. **Open GDPR Export**\
   Click your avatar at the top right, select **Account** and click **GDPR Export** under **Data & Account** in your account sidebar.

2. **Request the export**\
   In the **Export data** box, click **Export**.

   !["Export data" box on the GDPR export page with the "Export" button highlighted](images/02-daten-exportieren.en.webp)

3. **Confirm your password**\
   The **Confirm Password** dialog opens, even if you have confirmed your password shortly before. Enter your password there. The message **Data export in progress** appears.

4. **Wait for the email**\
   We compile your data automatically and send you a download link by email.

5. **Download the export**\
   Open the link in the browser in which you are signed in to EmeraldHost. The export cannot be downloaded without signing in.

> [!IMPORTANT]
> The download link is valid for 7 days. After that the export is deleted and you have to request a new one. You can request an export at most twice per hour.

## Before you delete your account

Deleting your account is only possible if these preconditions are met:

- **No active servers**: there must be no active server left in the teams you own. This also applies to stopped servers and to servers that are currently being set up. Servers must have expired first.
- **No active domains**: the domains of these teams must have expired first as well.
- **No open orders**: complete or cancel open payments. If an order is waiting for availability, our support team can help.

If a precondition is not met, the dashboard does not send a deletion link and tells you the reason, e.g. "Your account cannot be deleted while you have active servers. Please wait until all servers have expired."

Before deleting, also take care of these points:

1. **Check automatic renewal**\
   So that your servers and domains can expire, no automatic renewal may be set up anymore. [Renew services](/tutorials/general/billing/renew-services) explains how to manage it.

2. **Hand over servers or domains**\
   If a server should keep running, transfer it to another user first, see [Transfer services](/tutorials/general/teams/transfer-services).

3. **Save invoices and data**\
   Download your invoices, see [Download invoices](/tutorials/general/billing/download-invoices), and request a data export if needed.

4. **Mind your balance**\
   Any remaining balance on your account is lost when you delete it.

> [!CAUTION]
> Account deletion is permanent and cannot be undone. All data, teams, tickets and balance are irreversibly lost.

## Delete your account

1. **Open Delete Account**\
   In your account sidebar, click **Delete Account** under **Data & Account**. Under **How it works** you see the three steps of the deletion.

2. **Request the deletion**\
   In the **Permanently delete account** box, click **Request deletion**. **Check your email** appears.

   !["Permanently delete account" box with the "Request deletion" button highlighted](images/02-loeschung-anfordern.en.webp)

3. **Open the link in the email**\
   We send a confirmation link to your email address. Open it in the browser in which you are signed in with this account. The link is valid for 1 hour.

4. **Complete the deletion**\
   After you click the link, your account is anonymized and all data is deleted. You are signed out and redirected to the homepage, where "Your account has been deleted." appears.

You don't need a password for the deletion. It therefore also works if you only sign in with Discord, Google or Twitch.

> [!NOTE]
> If the link has expired, request a new one on the same page. If you ordered a new server between the request and the click, the deletion is cancelled and you see the reason on the **Delete Account** page.

### If the deletion is completed later

If one of your VPS cannot be reached during the deletion, we accept the deletion and try to complete it automatically over the next few hours. Until then your account remains in place. If you can still sign in after that, the deletion could not be completed. Request it again or open a [support ticket](/tutorials/general/create-support-ticket).
