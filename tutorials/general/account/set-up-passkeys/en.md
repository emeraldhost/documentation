---
slug: "set-up-passkeys"
language: "en"
title: "How to Set Up Passkeys for Your Account"
description: "Add passkeys, sign in without a password, use passkeys as a second factor and remove passkeys you no longer need"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Passkeys"
sort: 5
related: ["general/account/set-up-two-factor-authentication", "general/account/create-account-and-sign-in", "general/account/connect-social-logins", "general/account/manage-sessions-and-login-history"]
---

A **passkey** replaces your password with your device: you confirm the sign-in e.g. by fingerprint, face recognition or with a security key instead of typing a password. You manage your passkeys in your account under **Security**.

## Prerequisites

- A device and a browser that support passkeys. If your browser does not support passkeys, the **Manage passkeys** dialog shows the hint "Your browser does not support passkeys."
- The **Email One-Time Code** is disabled. As long as it is active, you cannot use passkeys. More in [Set up two-factor authentication](/tutorials/general/account/set-up-two-factor-authentication).

## Add a passkey

1. **Open Security**\
   Click your profile picture or username in the top right and choose **Account**. In the left sidebar, click **Security** under **Profile**.

2. **Manage passkeys**\
   In the **Passkeys** card, click **Manage** and confirm your password in the **Confirm Password** dialog. If your account has no password, you confirm with a connected provider or a code by email. The **Manage passkeys** dialog opens.

   !["Passkeys" card under Security with the "Manage" button highlighted](images/02-passkeys-verwalten.en.webp)

3. **Choose a name**\
   Enter a name under **Name** that helps you recognize the device later, e.g. "MacBook Touch ID". You cannot add a passkey without a name.

   !["Manage passkeys" dialog with one existing passkey; the "Name" field with "MacBook Touch ID" and the "Add passkey" button, highlighted together (1)](images/03-passkey-namen-vergeben.en.webp)

4. **Add the passkey**\
   Click **Add passkey**. If the authenticator app or another passkey is already active, you first confirm in the **Confirm with your second factor** dialog.

5. **Confirm on your device**\
   Your browser or operating system now asks you to confirm, e.g. by fingerprint, face recognition or security key. Confirm it. The message "Passkey added." then appears, and the **Passkeys** card shows how many passkeys are active.

You cannot change the name of a passkey later. So choose it in a way that you can still tell which device it belongs to in a few months.

> [!WARNING]
> There are no recovery codes for passkeys. If you lose access to all devices with your passkeys and have not set up an authenticator app, only our [support](https://emeraldhost.de/en/support) can sign you back in. So it is best to add several passkeys, e.g. on your smartphone and laptop, or to also set up the authenticator app.

## Sign in with a passkey

1. **Open the sign-in page**\
   On emeraldhost.de, click **Log in** in the top right.

2. **Choose passkey**\
   Click **Sign in with passkey**. You do not need your email address or password for this.

   ![Sign-in page with the "Sign in with passkey" button highlighted](images/02-mit-passkey-anmelden.en.webp)

3. **Confirm on your device**\
   Choose your passkey and confirm on your device, e.g. by fingerprint or face recognition.

If this does not work, you see the message "Passkey sign-in failed. Please try again or use your password." You can then sign in with your password as usual.

## Passkey as a second factor

As soon as you have added a passkey, it also protects your account as a second factor. When you sign in with your password or with Discord, Google or Twitch, the **Confirm with your passkey** dialog opens afterwards. Click **Confirm with passkey** and confirm on your device.

> [!IMPORTANT]
> If you also set up the authenticator app, you can switch to the app code in the dialog with **Use your authenticator app or a recovery code**. Without the authenticator app this fallback does not exist. So keep a device with your passkey at hand when you sign in on a new computer.

## Your passkeys at a glance

The **Manage passkeys** dialog lists all passkeys of your account with their names. Below each name you see when you last used the passkey ("Last used …") or "Not used yet". This helps you spot passkeys of devices you no longer use.

## Remove a passkey

1. **Open Manage passkeys**\
   Under **Security**, click **Manage** in the **Passkeys** card and confirm your password.

2. **Remove**\
   Click **Remove** next to the passkey.

3. **Confirm your identity**\
   In the **Confirm with your second factor** dialog, confirm with a passkey or a code from your authenticator app. The message "Passkey removed." then appears.

After deleting a passkey here, it is best to also remove it from your password manager or device. Otherwise it stays saved there but no longer works with us.

> [!NOTE]
> If the passkey is your only way to sign in because your account has no password and no connected provider, **Remove** is locked. The hint then reads "This passkey is your only way to sign in. Set a password or link a provider first."

> [!TIP]
> We inform you by email about every added or removed passkey. If you receive such an email without having changed anything yourself, check which devices are signed in under [Manage sessions and login history](/tutorials/general/account/manage-sessions-and-login-history) and change your password.
