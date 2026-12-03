---
slug: "manage-sessions-and-login-history"
language: "en"
title: "How to Check Your Sessions, Login History and Email Log"
description: "Sign out signed-in devices, check past sign-ins and view or resend sent emails in the email log"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Sessions and Login History"
sort: 7
related: ["general/account/set-up-two-factor-authentication", "general/account/set-up-passkeys", "general/account/create-account-and-sign-in", "general/account/manage-notifications"]
---

Under **Active Sessions** you see on which devices you are currently signed in and sign out devices you no longer use. The **Login History** shows past sign-in attempts, and the **Email Log** lists every email we have sent you. This lets you spot quickly whether someone else has access to your account, or find an email that never arrived.

## Manage active sessions

A session is created every time you sign in in a browser. It lasts until you sign out or it expires.

1. **Open Security**\
   Click your avatar at the top right, select **Account** and click **Security** in your account sidebar.

2. **Open the sessions**\
   In the **Active Sessions** box, click **Manage**. If you have not confirmed your password shortly before, the **Confirm Password** dialog opens first. Enter your password there. The badge next to **Manage** shows how many sessions are currently active.

   !["Active Sessions" box with the "3 active" badge and the "Manage" button highlighted](images/02-aktive-sitzungen-verwalten.en.webp)

3. **Check the devices**\
   The **Active Sessions** dialog lists every signed-in device with browser, operating system, IP address and "Last active". The device you are using right now is marked **This device**.

4. **Sign out a device**\
   Click **Sign out** next to the device. **Sign out all others** signs out every device except this one. The sign-out happens right away. "The session has been ended." or "All other sessions have been ended." appears.

   !["Active Sessions" dialog with three devices, the current one labelled "This device", with the "Sign out" button (1) of another device and "Sign out all others" (2) highlighted](images/04-geraet-abmelden.en.webp)

The signed-out device shows the message "You have been signed out on this device." We also send you an email that a session was ended. This email cannot be switched off.

> [!NOTE]
> **Sign out all others** also resets "Remember me" everywhere, including on this device. You stay signed in here, but once your current session expires you are no longer signed in again automatically.

You cannot end the session you are currently using here. To do that, sign out with **Logout** in your avatar menu.

## View the login history

The login history lists every sign-in to your account, including failed ones.

1. **Open the login history**\
   In your account sidebar, click **Login History** under **Activity**. Alternatively, click **View** in the **Login History** box on the **Security** page.

2. **Use the period and search**\
   Choose the year from the select field on the right. Use the **Search...** field to filter, e.g. by browser, operating system or IP address.

3. **Check the entries**\
   Each row shows **Time**, **Device**, **Country**, **IP address** and **Status**.

   !["Login History" table with time, device, country, IP address and status, a "2FA blocked" entry highlighted](images/03-anmeldeverlauf-eintraege.en.webp)

| Status | Meaning |
| --- | --- |
| **Successful** | The sign-in worked. |
| **Failed** | Someone tried to sign in to your account with a wrong password. |
| **2FA blocked** | The password was correct, but the second factor was wrong. The sign-in was blocked. |

Entries are kept for 90 days; older sign-ins disappear from the list. A sign-in attempt with an email address that does not belong to any account does not show up anywhere.

> [!TIP]
> Several **2FA blocked** entries you did not cause yourself mean that someone knows your password. Change it right away as described in the next section.

## If you spot a sign-in you don't recognize

If you see a device, a location or a sign-in you don't know, proceed like this:

1. **Change your password**\
   Change your password in the **Password** box on the **Security** page. This automatically signs out every other device. More on this under [Create an account and sign in](/tutorials/general/account/create-account-and-sign-in).

2. **Sign out other devices**\
   Check under **Active Sessions** that only your own devices are left, and use **Sign out all others** if needed.

3. **Set up a second factor**\
   Protect your account additionally with [two-factor authentication](/tutorials/general/account/set-up-two-factor-authentication) or a [passkey](/tutorials/general/account/set-up-passkeys).

4. **Inform support**\
   If you suspect that someone has made changes to your account or your servers, open a [support ticket](/tutorials/general/create-support-ticket).

## Use the email log

The email log shows every email we have sent you. This helps if an email did not arrive or you deleted it.

1. **Open the email log**\
   In your account sidebar, click **Email Log** under **Activity**.

2. **Find the email**\
   Choose the year on the right and search with the **Search...** field. Each row shows **Subject**, **Category**, **Resource** (e.g. the server concerned) and **Sent**.

3. **View or resend**\
   Open the three-dot menu in the row. **View** opens the email exactly as we sent it. **Resend** sends it again to your current email address.

   ![Email Log with the three-dot menu of an email open, the menu with "View" and "Resend" highlighted](images/03-email-log-ansehen-erneut-senden.en.webp)

> [!NOTE]
> Emails with codes or links that grant access to your account (e.g. sign-in code, password reset, account deletion or team invitation) are listed as "Security-related email (content protected)". You can neither view nor resend them. The menu is also missing for any other email whose content is not stored. In this case, request a new email, e.g. with **Forgot password?** on the sign-in page.

You can use **Resend** up to 5 times per hour. If an email still does not arrive, check your spam folder and whether your email address under **My Profile** is correct, see [Manage profile and billing details](/tutorials/general/account/manage-profile-and-billing-details).

> [!TIP]
> You decide yourself which messages reach you by email. You can find out how under [Manage notifications](/tutorials/general/account/manage-notifications).
