---
slug: "change-nameservers-and-dnssec"
language: "en"
title: "How to Change the Nameservers of Your Domain and Set Up DNSSEC"
description: "Enter your own nameservers, reset to the EmeraldHost nameservers and add DNSSEC keys for your domain"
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
short_title: "Nameservers and DNSSEC"
sort: 8
related: ["domains/manage-dns-records", "domains/transfer-domain-away", "domains/about-dns-records", "domains/connect-server-to-domain"]
---

The **nameservers** are the servers that tell the internet where your domain points. By default your domain uses the EmeraldHost nameservers, and you manage your DNS records directly in your domain's dashboard. If you prefer to manage your DNS records at another DNS provider, you enter that provider's nameservers and can additionally secure the domain there with **DNSSEC**.

## Prerequisites

- Your team role needs the **Nameservers** permission. It also covers DNSSEC. Learn more about roles in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).
- The domain must not be expired, in redemption or suspended. In these states, nameservers and DNSSEC cannot be changed.

## View the current nameservers

In the dashboard, open the **Domain** tab and click your domain. In the **Overview**, you find the **Nameservers** box on the right. It lists the nameservers set for your domain. Clicking an entry copies it.

If your domain uses the default nameservers, the box lists the EmeraldHost nameservers.

## Enter your own nameservers

1. **Open the dialog**\
   In the **Nameservers** box, click the three-dot menu at the top right and choose **Edit**. Alternatively, open the **Actions** dropdown at the top and choose **Edit Nameservers**. The **Configure Nameservers** dialog opens.

   !["Nameservers" box with the three-dot menu open and the "Edit" entry highlighted; "Reset" is below it](images/01-nameserver-bearbeiten-menue.en.webp)

2. **Enter the nameservers**\
   In **Nameserver 1** and **Nameserver 2**, enter the host names your DNS provider gives you, e.g. `ns1.emerald.game` and `ns2.emerald.game`. Two nameservers are required.

   !["Configure Nameservers" dialog with the nameservers ns1.emerald.game and ns2.emerald.game entered (1, step 2), the "Add Nameserver" button (2, step 3) and "Save" (3, step 4)](images/02-nameserver-konfigurieren.en.webp)

3. **Add more nameservers**\
   If you need more, click **Add Nameserver**. Up to four nameservers are possible in total. You remove additional fields with the trash icon next to them.

4. **Save**\
   Click **Save**. The button only becomes active once your input differs from the saved nameservers.

After saving, the new nameservers answer the DNS queries for your domain. You then manage your DNS records at the provider of these nameservers. According to the dialog, the change can take up to 48 hours to propagate worldwide.

> [!WARNING]
> If DNSSEC keys are set for your domain, every nameserver change removes them at the registry. If your new provider signs the zone too, add its key again afterwards, as described further down in the section **Add a DNSSEC key**.

If the change fails, the dashboard shows an error message and you also get a notification.

## Reset to the default nameservers

To use the EmeraldHost nameservers again, reset your domain:

1. **Choose reset**\
   In the **Nameservers** box, click the three-dot menu and choose **Reset**. If your domain already uses the default nameservers, resetting changes nothing.

2. **Confirm**\
   In the **Reset nameservers?** dialog, click **Reset**.

> [!CAUTION]
> When you reset, your DNS configurations on the external nameservers are lost. You set up the records you need again in the dashboard afterwards. DNSSEC keys that are set are removed at the registry as well. The **Reset to Default** button in the **Configure Nameservers** dialog also resets the nameservers, but there it happens immediately and without a further confirmation.

To learn how to create records afterwards, see [Manage DNS records](/tutorials/domains/manage-dns-records).

## What is DNSSEC?

DNSSEC signs the DNS answers of your domain. Resolvers, the servers that resolve DNS queries for devices on the internet, check this signature through a chain of trust that starts at the registry. For that, you store the public key of your zone there.

You can only set up DNSSEC here with your own nameservers. We currently do not offer DNSSEC for the EmeraldHost nameservers. You see the current state in the **Nameservers** box in the **DNSSEC** row:

| Display | Meaning |
| --- | --- |
| **Active** | At least one key is set. |
| **Inactive** | Your domain uses its own nameservers, but no key is set. |
| **Not available** | Your domain uses the EmeraldHost nameservers, so DNSSEC is not possible. |
| **Check** | Your domain uses the EmeraldHost nameservers, but keys are still set at the registry. Remove them, otherwise validating resolvers cannot resolve your domain. |

If the registry of your domain extension does not offer DNSSEC, this spot shows **No DNSSEC for this extension**.

## Add a DNSSEC key

You get the key from your DNS provider: it signs the zone and shows you the DNSKEY record of the key signing key (flags `257`). You do not need a DS record, the dashboard computes it from the DNSKEY.

1. **Open DNSSEC**\
   In the **Nameservers** box, click the **DNSSEC** row. The **DNSSEC** dialog opens.

   !["Nameservers" box with the "DNSSEC" row highlighted in the "Inactive" state](images/03-dnssec-zeile.en.webp)

2. **Add a key**\
   Click **Add key**. The **Add DNSSEC key** dialog opens.

   !["DNSSEC" dialog of a domain without keys with the "Add key" button highlighted](images/04-dnssec-schluessel-hinzufuegen.en.webp)

3. **Choose the algorithm**\
   Under **Algorithm**, choose the same algorithm your DNS provider uses for the zone. The **Flags** (`257 (KSK)`) and **Protocol** (`3 (DNSSEC)`) fields are fixed.

   !["Add DNSSEC key" dialog with algorithm 15 ED25519 (1, step 3), the pasted public key (2, step 4) and the key tag and DS digest (SHA-256) computed from it (3, step 5)](images/05-dnssec-schluessel-eintragen.en.webp)

4. **Paste the key**\
   Under **Public key**, paste the base64 key or the whole DNSKEY record.

5. **Compare the values**\
   The dashboard shows the **Key tag** and the **DS digest (SHA-256)** for the key. Compare both with the values your DNS provider shows.

6. **Add**\
   Click **Add**.

> [!CAUTION]
> Only add a key your zone is already signed with. A wrong key makes your domain unreachable for validating resolvers, as most registries do not check it. For `.de` domains, DENIC checks that the key is published on all nameservers and refuses the change otherwise. In that case you get a notification.

The dialog shows how many keys the registry accepts, e.g. "1 of 3 keys set". The question mark at the top right of the **DNSSEC** dialog opens a short DNSSEC help.

## Roll a key or switch DNSSEC off

- **Roll a key**\
  Add the new key first and only remove the old one once the new one is active.
- **Remove one key**\
  In the **DNSSEC** dialog, click the trash icon next to the key and confirm in the **Remove key?** dialog with **Remove**. If it is the last key, DNSSEC is disabled for your domain.
- **Switch DNSSEC off completely**\
  Click **Disable DNSSEC** and confirm in the **Disable DNSSEC?** dialog with **Disable**. All keys are deleted at the registry. If the row shows **Check**, the button is called **Remove keys**.

> [!IMPORTANT]
> A transfer or a nameserver change of a signed domain can cause validation errors. So switch DNSSEC off beforehand and on again at the new provider afterwards. When you change the nameservers here in the dashboard, we remove the keys automatically.

> [!TIP]
> If you want to move your domain to another provider, see [Move a domain to another provider](/tutorials/domains/transfer-domain-away). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
