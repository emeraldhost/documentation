---
slug: "manage-domain-contacts"
language: "en"
title: "How to Manage the Contacts of Your Domain and Change the Owner"
description: "Change the owner and admin of your domain, create and edit domain contacts in your account and add missing owner data"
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
short_title: "Manage Domain Contacts"
sort: 9
related: ["domains/nis2-domain-verification", "domains/transfer-domain-to-another-team", "domains/restore-expired-domain", "domains/register-domain"]
---

Every domain has contacts stored at the registry, the organization that manages the domain extension: the **Owner**, who holds the domain, and the **Admin**. In the dashboard these contacts are called **Domain contacts**. Here you learn how to switch them for a domain, maintain them in your account and add missing owner data.

> [!NOTE]
> Only the owner of the team the domain belongs to can see and change the domain contacts. Other team members see the note "Only the team owner can see the domain contacts." in the **Domain contacts** box. There is no separate team permission for this.

## View the contacts of a domain

In the dashboard, open the **Domain** tab and click your domain. In the **Overview**, the **Domain contacts** box shows the details of the **Owner** and below that the **Admin**. If the admin is the same contact, it says **Same as owner**.

## Change the owner or admin of a domain

1. **Open the dialog**\
   In the **Domain contacts** box, click **Actions** and choose **Change contacts**. The **Change contacts** dialog opens.

   !["Domain contacts" box with owner and admin, above them the open "Actions" menu with the "Change contacts" entry highlighted](images/01-kontakt-aendern-menue.en.webp)

2. **Choose the contacts**\
   In the **Contacts** step, choose one of your domain contacts for **Owner** and **Admin** each, or **Create a new contact**. For the admin you can also choose **Same as owner**. Below the selection you see whether the change is free of charge or what a change costs.

   !["Change contacts" dialog at the "Contacts" step with the newly chosen owner "Jonas" (1) and the admin "Same as owner" (2), below both the note "The change is free of charge."](images/02-kontakte-waehlen.en.webp)

3. **Check the preview**\
   The **Preview** step shows what happens to your domain: "Will be changed", "Costs …" or "Skipped" with the reason.

   !["Change contacts" dialog at the "Preview" step: owner and admin become "Jonas" (new), the domain emerald.game with the highlighted result "Will be changed" (1)](images/03-vorschau-pruefen.en.webp)

4. **Pay if needed**\
   If the change costs something, you choose how to pay in the **Payment method** step and check the price in the **Summary** step.

5. **Confirm the change**\
   Click **Change contacts**, or **Change with payment** for a paid change.

While the change is running, the box shows the note "The domain contacts are being changed." You get a notification once it is done.

> [!IMPORTANT]
> Whether changing the owner or the admin costs something depends on the domain extension. The dialog shows you the price before you confirm. According to the dialog, the domain's term may be extended during an owner change. If a paid change fails, you get the amount back as balance.

> [!WARNING]
> The registrar may send the new owner an email to confirm the details. Keep an eye on that inbox: if such a confirmation stays open, the domain can be deactivated. Learn more in [NIS2 domain owner verification](/tutorials/domains/nis2-domain-verification).

Contacts without a phone number cannot be selected. Add the number to your domain contacts in your account first.

### If the contacts cannot be changed

If **Change contacts** cannot be clicked, a hint on the menu entry names the reason and the next step. Common reasons:

- The domain is still being registered or transferred. Wait until it is active.
- The domain has expired or is in the redemption period. Restore it first, see [Restore an expired domain](/tutorials/domains/restore-expired-domain).
- A contact change for the domain is already running. Wait until it has finished.

## Manage domain contacts in your account

!["Domain contacts" page in the account with the contact list (contact ID, contact, address, domains, created) and the "New contact" button highlighted](images/04-domain-kontakte-im-konto.en.webp)

You find all your domain contacts in one place: open the user menu in the navigation bar, choose **Account** and click **Domain contacts** under **Resources** in the sidebar. From a domain's **Domain contacts** box, **Actions** → **View all contacts** takes you there as well.

The list shows **Contact ID**, **Contact**, **Address** and, under **Domains**, how many domains the contact is set for.

### Create a new contact

1. **Open the dialog**\
   Click **New contact**. The **New domain contact** dialog opens.

2. **Enter the details**\
   Enter the contact details. The email address matters: the registry sends confirmations there, such as the check of the owner's details.

3. **Create the contact**\
   Click **Create contact**. The contact is created at the registry right away and can then be picked when ordering, transferring or changing a domain's contacts.

### Edit a contact

1. **Choose edit**\
   Open the menu in the contact's row and choose **Edit**.

2. **Adjust the details**\
   Change the details in the **Contact details** step.

3. **Check the preview and save**\
   If the contact is set for domains, the **Preview** step shows what happens to each domain. Then click **Save**.

Free changes run in the background, and you get a notification once they are done. Paid domains are changed one by one afterwards: the **Change for …** button opens the domain in a new tab, where you confirm the price and pay.

### Delete a contact

Open the menu in the contact's row and choose **Delete**. This only works when the contact is no longer set for any domain. Deleting cannot be undone.

## Add missing owner data

For some domains no owner data is stored yet. In that case the dashboard shows the note **Add owner data**. Until you add the data, you cannot manage, renew or restore the domain.

1. **Open the dialog**\
   Click **Add owner data** in the note.

   !["Add owner data" notice in the domain management with the "Add owner data" button highlighted](images/05-inhaberdaten-hinweis.en.webp)

2. **Choose the owner**\
   Pick one of your domain contacts or create a new one. The contact becomes owner and admin of the domain.

   !["Add owner data" dialog with the chosen owner "Max Mustermann" (1) and the "Save owner data" button (2)](images/06-inhaber-waehlen.en.webp)

3. **Save**\
   Click **Save owner data**.

Only the team owner can do this as well. Team members see a note that they have to ask the team owner.

> [!TIP]
> If you want to hand the domain over to another user, use [Transfer a domain to another team or user](/tutorials/domains/transfer-domain-to-another-team) instead of an owner change. If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
