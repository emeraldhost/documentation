---
slug: "register-domain"
language: "en"
title: "How to Register a Domain with EmeraldHost"
description: "Search for your domain, choose the runtime and the domain contact, place the order and follow how the registration proceeds"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-02"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Register Domain"
sort: 1
related: ["domains/transfer-domain-to-emeraldhost", "domains/understand-domain-status", "domains/connect-server-to-domain", "domains/manage-domain-contacts"]
---

With the **domain search** you check whether your desired domain is still free and order it directly from us. A domain is an address on the internet such as `emerald.game`, under which you can later make your website, game server or TeamSpeak server reachable.

## Prerequisites

- An EmeraldHost account. You can search without signing in, but you have to be signed in to order.
- You can order for every team in which you hold the permission **Order for the Team**. This permission costs money and is therefore reserved for the team owner. In teams you own, you always have it (see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions)).

## Search for your domain

1. **Open the domain search**\
   On our website, click **Domains** in the menu.

2. **Enter a name**\
   Type your desired domain into the search field, e.g. `emerald.game`, and click **Check now**. If you enter the name without an extension, on larger screens you can preselect one via **All extensions** on the right of the field.

3. **Read the result**\
   At the top you see the result for exactly the name you entered. Below it, under **Alternative extensions**, you find the same name with other extensions, e.g. `.de` or `.net`. The prices are shown right next to each result.

   ![Search result for emeraldserver.de: at the top the free domain with its price and the "Register" button (1), below it "Alternative extensions" with the states "Available", "Already reserved" with the "Transfer" button (2) and "Premium domain, not available" (3)](images/01-suchergebnis.en.webp)

Each result has one of these states:

| Display | Meaning | Next step |
| --- | --- | --- |
| **Available now** (**Available** for the alternative extensions) | The domain is free. | Order it with **Register**. |
| **Already reserved** | The domain already belongs to someone. | If it belongs to you at another provider, move it to us with **Transfer** (see [Transfer a domain to EmeraldHost](/tutorials/domains/transfer-domain-to-emeraldhost)). |
| **Not available** (**Premium domain, not available** for the alternative extensions) | It is a premium domain that the registry sells at a special price. | We cannot register premium domains. Choose another extension or another name. |

### Rules for the domain name

If your name is not valid, the reason appears in red below the search field, e.g. "A domain name may be at most 63 characters long." A domain name

- may only contain the letters a to z, digits and hyphens,
- may be at most 63 characters long,
- may not start or end with a hyphen,
- may not have two hyphens in the third and fourth position.

We cannot register domains with umlauts or other special characters such as ä, ö, ü or ß at the moment.

> [!TIP]
> If we do not offer an extension, you see a message saying that we currently don't offer it, with alternatives below. Via the **support ticket** link in this message you can ask us for the extension.

## Order the domain

After clicking **Register**, the order page opens: your domain is shown at the top, below it "Register domain". On the right (at the bottom on a phone) you see the **Order overview** with the price and the button for the next step.

1. **Choose the runtime**\
   Under **Runtime** you choose for how many years you register the domain. The price for each runtime is shown directly in the selection. Which runtimes are possible is set by the registry of the extension. If there is only one, this step is skipped.

   !["Runtime" step of the order page for mysmp.eu with the list of runtimes from 1 to 10 years with their prices open and the selected runtime "for 1 year" (1)](images/02-laufzeit-waehlen.en.webp)

2. **Provide contact information**\
   Click **Provide contact information**. In the step **Contact Information** you decide who is entered as the owner of the domain. Under **Existing domain contact** you pick a contact you have already created, or **Create a new domain contact**. Sex, first name, last name, country, street, house number, postal code, city and a phone number are required. Fields you have already stored in your account are prefilled.

   !["Contact Information" step with the existing domain contact Max Mustermann selected (1), below it the contact details taken from it with the address Musterstraße 1, 12345 Musterstadt and the phone number](images/03-kontaktinformationen-angeben.en.webp)

3. **Fill in additional requirements**\
   Some extensions require further details. In that case the step **Additional Requirements** appears below the contact information with the fields the registry needs. For some extensions the tax number in the contact becomes required as well.

4. **Choose a payment method**\
   Click **Select payment method**. Choose a payment method or use your balance via **Use your available balance for payment**. If you belong to one or more teams, you then choose under **Team** which team the domain is ordered for.

   !["Payment method" step of the domain order with the option "Use your available balance for payment" (1) and the payment methods with the saved credit card (2)](images/04-zahlungsmethode-waehlen.en.webp)

5. **Redeem a voucher (optional)**\
   In the **Order overview**, click **Do you have a voucher?**, enter your code and click **Apply**.

6. **Place the order**\
   In the **Order overview**, tick the checkbox requesting that performance of the service begins immediately. Only then does the button **Order with costs** become active. Click it to complete the order. If billing details are still missing, the button first reads **Complete payment data**. Fill them in in the dialog that follows, then **Order with costs** appears.

   !["Order overview" for mysmp.eu with a 1 year runtime and the total price €16.48, the confirmation for the immediate start of the service ticked (1) and the "Order with costs" button (2)](images/05-bestellen.en.webp)

> [!IMPORTANT]
> Check the contact details carefully. They are entered at the registry as the owner of the domain. The registry sends confirmations to the contact's email address, e.g. for the check of the owner's details. If such a confirmation is not completed, the domain can be deactivated (see [NIS2 domain owner verification](/tutorials/domains/nis2-domain-verification)). If you leave the email field empty, we use the email address of your account.

> [!NOTE]
> Some extensions may only be registered by owners living or based in certain countries. If the country of your contact does not match, the order page shows a notice with the rule of the extension.

How payment, balance and vouchers work in detail is explained in [Order a server](/tutorials/general/billing/order-a-server), [Top up your balance](/tutorials/general/billing/top-up-balance) and [Redeem a voucher](/tutorials/general/billing/redeem-voucher).

## After the order

1. **Registration pending**\
   As soon as the order is paid, we apply for the domain at the registry. In the dashboard you find it under the **Domain** tab with the status **Registration pending**. How long the registration takes is decided by the registry of the extension.

2. **Domain is active**\
   Once the registry has confirmed the registration, the status changes to **Active**. From now on you can create DNS records, set up redirects and connect your servers to the domain.

3. **If the registration fails**\
   If the registry rejects the registration, the order fails. The domain then disappears from your list, and we credit the full amount to your balance.

What each status means is explained in [Understand the domain overview and status](/tutorials/domains/understand-domain-status).

## Next steps

- [Connect a server to your domain](/tutorials/domains/connect-server-to-domain)
- [Manage DNS records](/tutorials/domains/manage-dns-records)
- [Set up redirects](/tutorials/domains/set-up-redirects)
- [Manage domain contacts](/tutorials/domains/manage-domain-contacts)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
