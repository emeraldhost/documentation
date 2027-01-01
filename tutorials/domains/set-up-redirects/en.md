---
slug: "set-up-redirects"
language: "en"
title: "How to Set Up Redirects for Your Domain"
description: "Redirect your domain or a subdomain to another website directly or embedded in an iframe, and change or delete it"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-10"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Redirects"
sort: 7
related: ["domains/manage-dns-records", "domains/connect-server-to-domain", "domains/understand-domain-status"]
---

With a **redirect** you automatically send visitors of your domain to another website. If someone types `emerald.game` into their browser, for example, they end up on your Discord server, your shop or your site at another provider. You do not need a web server of your own for this.

> [!IMPORTANT]
> A redirect only works when your address is opened via `http://`, e.g. `http://emerald.game` or simply `emerald.game` without a prefix. Opening `https://emerald.game` is not supported: no connection is made. So share links to your redirect without `https://`. The target URL itself can start with `https://` as usual.

## Prerequisites

- The team permission **Redirects**.
- Your domain is not expired, not in redemption and not suspended.
- Your domain uses our nameservers (the **Overview** then shows **Default nameservers active** in the **Nameservers** box).

## Open redirects

You can reach the page in two ways:

- Open your domain's dashboard and click **Redirects** in the left sidebar.
- In the dashboard, open the **Actions** dropdown and choose **Redirects**.

At the top of the page there is a notice that redirects are routed via a specific IP address, that an A record is created automatically and that redirects only work when opened via `http://`. The table below shows your redirects with **Name**, **Type** and **Target URL**. Use **Search redirects...** to filter the list.

## The two types

| Type | What happens |
| --- | --- |
| **Direct redirect** | The browser is sent to the target URL. The address bar then shows the target URL. |
| **Embedded (iframe)** | The target page is shown inside a frame (iframe). Your domain stays in the address bar. |

> [!TIP]
> Many websites do not allow being shown inside someone else's frame. If the page stays empty with **Embedded (iframe)**, use **Direct redirect**.

## Create a redirect

1. **Open the dialog**\
   Click **Create redirect** at the top right. If you do not have a redirect yet, you find the button in the middle of the empty list. The **Create Redirect** dialog opens.

   ![Empty redirect list with the "Create redirect" button highlighted in the middle](images/01-weiterleitung-erstellen-button.en.webp)

2. **Enter the name**\
   Under **Name**, enter which address should redirect: `@` for the domain itself (`emerald.game`) or e.g. `www` for `www.emerald.game`.

   !["Create Redirect" dialog with name "@" (1), the preselected redirect type "Direct redirect" and the target URL https://emeraldhost.de/shop (2)](images/02-weiterleitung-dialog.en.webp)

3. **Choose the type**\
   Under **Redirect type**, choose between **Direct redirect** and **Embedded (iframe)**. **Direct redirect** is preselected.

4. **Enter the target**\
   Under **Target URL**, enter the full address to redirect to, including `https://`, e.g. `https://emeraldhost.de/shop`. The target URL may be at most 255 characters long. Below it, the notice reads: "The redirect only works when your address is opened via http://. Opening it via https:// is not supported, even if the target URL starts with https://."

5. **Save the redirect**\
   Click **Create**. The message "Redirect created. The A record was created automatically." appears.

The redirect automatically creates an A record for the same name under **DNS Records**. You recognize it there by **Redirect (Auto-managed)** in the **Connected with** column.

> [!IMPORTANT]
> There is only one redirect per name, and it occupies that name. If there already is an A, AAAA, CNAME or ALIAS record under the name, e.g. because you connected a server there, the redirect is refused: "A A record already exists for this subdomain. Please delete it first or choose a different subdomain." Conversely, you cannot create such a record on a name that has a redirect.

> [!TIP]
> If you want to redirect `emerald.game` and `www.emerald.game`, create two redirects: one with the name `@` and one with the name `www`.

## Edit a redirect

1. **Open the redirect**\
   Click the row of the redirect in the table, or open the menu (**…**) on the right and choose **Edit**. The **Edit Redirect** dialog opens.

   ![Redirect list with "@" as "Direct redirect" to https://emeraldhost.de/shop and "www" as "Embedded (iframe)", the menu open and the "Edit" entry highlighted](images/03-weiterleitung-bearbeiten-menue.en.webp)

2. **Change type or target**\
   Change the **Redirect type** or the **Target URL**. You cannot change the name. If you need a different name, delete the redirect and create a new one.

3. **Save the change**\
   Click **Update**. The message "Redirect updated." appears.

## Delete a redirect

1. **Open the menu**\
   In the row of the redirect, open the menu (**…**) and choose **Delete**.

2. **Confirm the deletion**\
   The **Delete Redirect** dialog asks whether you really want to permanently delete the redirect. Click **Delete** to remove it, or **Cancel**.

> [!WARNING]
> Deleting cannot be undone. The associated A record is deleted automatically along with it. Afterwards the address leads nowhere until you create a new redirect or a new DNS record.

## If the redirect does not work

- Opening via `https://` does not work\
  If you open your address with `https://` in front, e.g. `https://emerald.game`, no connection is made. This is not a mistake in your settings: redirects only work when opened via `http://`. Open the address with `http://` or without any prefix, and share it that way too.
- The embedded page stays empty\
  The target page does not allow being shown inside someone else's frame. Use **Direct redirect** instead of **Embedded (iframe)**.

## Next steps

- [Manage DNS records](/tutorials/domains/manage-dns-records)
- [Connect a server to your domain](/tutorials/domains/connect-server-to-domain)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
