---
slug: "connect-social-logins"
language: "en"
title: "How to Connect Discord, Google or Twitch to Your Account"
description: "Register and sign in with Discord, Google or Twitch, connect and disconnect providers and know the restrictions"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Connect Discord, Google or Twitch"
sort: 3
related: ["general/account/create-account-and-sign-in", "general/account/set-up-two-factor-authentication", "general/account/set-up-passkeys", "general/account/manage-profile-and-billing-details"]
---

Instead of using your email and password, you can also sign in with **Discord**, **Google** or **Twitch**. These providers are also called social logins: you confirm the sign-in at the provider, and we then let you into your EmeraldHost account. Under **Connections** you link the providers to your account or disconnect them again.

## Register or sign in with a provider

1. **Open the sign-in or registration page**\
   On emeraldhost.de, click **Log in** or **Register** in the top right.

2. **Choose a provider**\
   Click **Discord**, **Google** or **Twitch** at the top of the page. The provider you used last is marked **Last used**.

   ![Sign-in page with the buttons for Discord, Google and Twitch highlighted](images/02-anbieter-waehlen.en.webp)

3. **Confirm at the provider**\
   Sign in at the provider and allow access. You then return to EmeraldHost.

What happens next depends on whether an account already exists:

- **The provider is already connected to your account:** you are signed in.
- **No account exists yet with the provider's email address:** we create a new account. We build the username from your username at the provider or, if the provider does not send one, from the part of your email address before the @ (without special characters, with digits added if needed). You can change it later in your profile. If the provider did not report your email address as verified, we also send you a confirmation email.
- **An account with this email address already exists:** we do not link the provider automatically. Sign in with your email and password and then connect the provider as described below. Exception: if you only bought a gift card or donated with this address without an account so far and the provider confirms your email address, we take over this guest account and sign you in.

> [!NOTE]
> Signing in with a provider only replaces your password. If you set up two-factor authentication, a passkey or the email one-time code, we still ask for this second step afterwards. After signing in with a provider you stay signed in on this device, like with **Remember me**. On devices that are not yours, sign out afterwards.

### Messages when signing in

| Message | Meaning |
| --- | --- |
| "An account with this email already exists. …" | An account already exists for this email address. Sign in with your email and password and connect the provider in your account settings. |
| "The provider did not return an email address. …" | Without an email address we cannot create an account. Sign in with your email and password and connect the provider afterwards. |

## Connect a provider to your account

1. **Open Connections**\
   Click your profile picture or username in the top right and choose **Account**. In the left sidebar, click **Connections** under **Profile**. There you see all providers. Connected ones show the **Connected** label, the others show the button to connect them.

2. **Start the connection**\
   For the provider you want, click **Connect with Discord**, **Connect with Google** or **Connect with Twitch**.

   !["Connections" page with Discord, Google and Twitch and the "Connect with Discord" button highlighted](images/02-verbindung-starten.en.webp)

3. **Confirm your identity**\
   In the **Confirm Password** dialog, enter your current password and click **Confirm**. If your account has no password, you confirm with an already connected provider, a passkey or a code by email instead. If you confirmed recently, this step is skipped.

4. **Sign in at the provider**\
   Sign in at the provider and allow access. You then land on **Connections** again, and the provider shows **Connected**. If you see the message "This provider account is already linked to another EmeraldHost account. …" instead, your account at the provider already belongs to another EmeraldHost account. Disconnect it there first.

Your account at the provider may use a different email address than your EmeraldHost account.

> [!TIP]
> If you connect Discord and are on our Discord server, you automatically get the "Customer" role there within a few minutes.

## Disconnect a provider

1. **Choose disconnect**\
   Under **Connections**, click **Disconnect from Discord**, **Disconnect from Google** or **Disconnect from Twitch** for the provider.

2. **Confirm the disconnect**\
   In the **Disconnect provider?** dialog, click **Disconnect**. If the dashboard then asks for your password, confirm it in the **Confirm Password** dialog.

If your account has no password and your account email belongs to the provider you disconnect, the **Update account email** dialog also opens. Choose an email address from your remaining connections there and click **Apply and disconnect**. This keeps your account reachable by email.

> [!WARNING]
> You cannot disconnect your last way to sign in. If the provider is your only access, the button is locked and shows the hint "Set a password or connect another provider first to be able to disconnect this one." So first set a password under **Security**, connect another provider or add a [passkey](/tutorials/general/account/set-up-passkeys).

## Restrictions with connected providers

- **Email address locked:** as long as at least one provider is connected, you cannot change your email address in your profile. The profile then shows "You cannot change your email address because your account is linked with a sso provider." Disconnect all providers first if you want to change the address.
- **Account without a password:** if you registered with a provider, your account has no password yet. The **Password** card under **Security** then shows **Set** instead of **Change**. Alternatively, set a password with **Forgot password?** on the sign-in page.
- **Confirmations without a password:** wherever the dashboard otherwise asks for your password, you confirm through the provider (e.g. **Confirm with Discord**), with a passkey or with a code by email.

> [!TIP]
> To protect your account even better, also set up [two-factor authentication](/tutorials/general/account/set-up-two-factor-authentication). Learn how to change your email address and other profile details in [Manage profile and billing details](/tutorials/general/account/manage-profile-and-billing-details).
