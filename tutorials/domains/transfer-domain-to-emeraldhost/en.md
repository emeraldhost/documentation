---
slug: "transfer-domain-to-emeraldhost"
language: "en"
title: "How to Transfer Your Domain to EmeraldHost"
description: "Transfer a domain to EmeraldHost with the auth code from your current provider and follow the status of the transfer"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Transfer Domain In"
sort: 2
related: ["domains/register-domain", "domains/understand-domain-status", "domains/manage-dns-records", "domains/transfer-domain-to-another-team"]
---

If your domain is registered with another provider, you can move it to EmeraldHost with a **transfer**. For this you need the **authorization code** (auth code for short), a password for your domain that your current provider gives you. It proves that you are allowed to move the domain.

## Prerequisites

- An EmeraldHost account you are signed in to.
- The permission **Order for the Team** in the team the domain should move to. This permission is reserved for the team owner.
- The auth code of your domain from your current provider.

## Before the transfer

- **Get the auth code**\
  You get the code from your current provider. Where exactly depends on their customer area.

- **Switch off DNSSEC**\
  DNSSEC is a signature for the DNS answers of your domain. If it is active at your current provider, switch it off there before the transfer. After the move the domain uses our nameservers, and they do not sign.

- **Write down your DNS records**\
  Note the DNS records your domain has at your current provider, e.g. for your website or your emails. That way you can check after the move whether everything you need is set up with us (see [Manage DNS records](/tutorials/domains/manage-dns-records)).

> [!WARNING]
> If you leave DNSSEC active at your old provider, your domain may not resolve for a while after the move: your website and emails are then unreachable.

## Start the transfer

1. **Search for the domain**\
   On our website, click **Domains** in the menu, enter your domain into the search field and click **Check now**.

2. **Choose transfer**\
   Since your domain is already registered, the result shows **Already reserved** with the question "Is this your domain?". Click **Transfer**. The order page opens: your domain is shown at the top, below it "Transfer domain".

3. **Enter the auth code**\
   In the step **Authorization Code**, enter the code into the field **Enter the domain authorization code**. Make sure you copy it exactly as your provider shows it.

   !["Authorization Code" step of the order page for emeraldhost.de with the auth code entered (1) and the note to turn off DNSSEC at the previous provider before the transfer](images/01-auth-code-eingeben.en.webp)

4. **Choose the runtime**\
   Under **Runtime**, choose for how many years you keep the domain with us. The price for each runtime is shown directly in the selection.

5. **Provide contact information**\
   Click **Provide contact information**. The button only becomes active once you have entered an auth code. Decide who is entered as the owner of the domain: choose an existing contact under **Existing domain contact** or **Create a new domain contact**.

   !["Order overview" for emeraldhost.de with a 1 year runtime, the total price and the "Provide contact information" button (1), active once the auth code is entered](images/02-kontaktinformationen-angeben.en.webp)

   !["Contact Information" step with the existing domain contact Max Mustermann selected (1), below it the contact details taken from it with the address Musterstraße 1, 12345 Musterstadt and the phone number](images/03-domain-kontakt-waehlen.en.webp)

6. **Choose a payment method and order**\
   Click **Select payment method**, choose a payment method or your balance and, under **Team**, the team for the domain. In the **Order overview**, tick the checkbox requesting that performance of the service begins immediately and click **Order with costs**. If billing details are still missing, the button first reads **Complete payment data**. Fill them in in the dialog that follows, then **Order with costs** appears.

   !["Order overview" for the transfer of emeraldhost.de with the confirmation for the immediate start of the service ticked (1) and the "Order with costs" button (2)](images/04-bestellen.en.webp)

The individual fields and the payment work as for a new domain. More on this in [Register a domain](/tutorials/domains/register-domain).

### Rules for the auth code

The code must be between 6 and 255 characters long. Letters, digits and special characters such as `+`, `/`, `=` or `#` are allowed, but no spaces. When you copy the code, make sure no space at the start or end is copied along.

### The domain is already with EmeraldHost in another team

If the domain already belongs to another team at EmeraldHost, the transfer only works with the code the current owner fetches in their dashboard. If the code does not match, the message "This authorization code does not match emerald.game. Ask the current owner to fetch the code again in their dashboard and enter the new code here." appears.

> [!TIP]
> If you only want to move a domain between your own teams or hand it over to another user with us, you do not need a transfer with auth code. Use the **Transfer Domain** function instead, see [Transfer a domain to another team](/tutorials/domains/transfer-domain-to-another-team).

## After the order

1. **Transfer pending**\
   As soon as the order is paid, we start the transfer at the registry. In the dashboard you find the domain under the **Domain** tab with the status **Transfer pending**. How long it takes is decided by the registry and your current provider.

2. **Domain is active**\
   Once the transfer is complete, the status changes to **Active**. From now on you manage the domain with us.

3. **If the transfer fails**\
   If the transfer is rejected, the order fails. The domain then disappears from your list, and we credit the full amount to your balance. Check the code with your current provider and start the transfer again.

> [!IMPORTANT]
> After the move your domain uses our nameservers. Right afterwards, check under **DNS Records** whether all records for your website, your emails and your servers are there, and create any that are missing.

## Next steps

- [Understand the domain overview and status](/tutorials/domains/understand-domain-status)
- [Manage DNS records](/tutorials/domains/manage-dns-records)
- [Connect a server to your domain](/tutorials/domains/connect-server-to-domain)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
