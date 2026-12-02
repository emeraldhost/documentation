---
slug: "show-or-reset-root-password"
language: "en"
title: "How to Show or Reset the Root Password of Your Root Server"
description: "Show and copy the root password of your root server in the dashboard and generate a new, random password"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Show or Reset Root Password"
sort: 3
related: ["rootserver/basic-configuration/change-root-password", "rootserver/dashboard/use-vnc-console", "rootserver/dashboard/manage-ssh-keys", "rootserver/linux/connect-to-linux-server"]
---

You need the **Root Password** to log in to your root server as administrator, e.g. via SSH or through the VNC console. On Linux, root is the user with all permissions. You find the password in the dashboard and can generate a new, random password there at any time.

## Show and copy the root password

1. **Open the overview**\
   Open your server's dashboard. You land on the **Overview**.

2. **Find the row**\
   The **Server Information** box contains the **Root Password** row. The password is hidden at first.

   !["Server information" card with the "Root password" row highlighted: the hidden password, next to it the eye icon "Show password" and the "Regenerate password" icon](images/01-root-passwort-anzeigen.webp)

3. **Show the password**\
   Click the eye icon **Show password**. **Hide password** hides it again.

4. **Copy the password**\
   Click the password itself to copy it to your clipboard.

On Linux you log in with the user `root`, on Windows with `Administrator`.

> [!NOTE]
> You only see the **Root Password** row if your team role has the **View and Reset Root Password** permission. Without it, the row is missing from **Server Information**.

## Generate a new password

1. **Open the dialog**\
   In the **Root Password** row, click the icon with two arrows in a circle (**Regenerate password**). The **Rotate Password** dialog opens.

2. **Read the notice**\
   The dialog points out that the old password becomes invalid. Have a safe place ready, e.g. a password manager.

3. **Generate the password**\
   Click **Rotate Password**. The dashboard generates a random password with 16 characters and sets it directly in your running server for the user `root`.

   !["Regenerate password" dialog with the note that the old password stops working and the "Regenerate password" button highlighted](images/02-passwort-neu-generieren.webp)

4. **Check the result**\
   On success, the message "Password rotated" appears and the password is shown under **New Password** in the dialog and in **Server Information**. Store it securely.

> [!WARNING]
> Watch the message after the click. If "Password rotation failed" appears, nothing was changed and your previous password stays valid, even if the dialog still shows a password.

## Requirements for a new password

- **The server is running**\
  The password is set in the running operating system. If the server is stopped, this fails.
- **The QEMU Guest Agent is active**\
  This is a small program inside your server's operating system that the dashboard uses to set the password. If it is missing, e.g. because you installed your own system from an ISO or removed the agent, **Regenerate password** does not work.
- **No other action is running**\
  While e.g. a backup or a reinstall is running, the request is refused. It also does not work while your server has expired or is suspended.
- **A Linux system**\
  **Rotate Password** sets the password for the user `root`. On a Windows server it does not change the `Administrator` password. Change it inside the system instead.

## Dashboard and password inside the system

The dashboard only knows the password it set itself. If you change the root password directly on the server, e.g. with `passwd` as described in [Change the root password](/tutorials/rootserver/basic-configuration/change-root-password), the dashboard keeps showing the old password.

| Method | Where it happens | What the dashboard shows |
| --- | --- | --- |
| **Rotate Password** | Dashboard, random password | The new password |
| `passwd` in the system | On the server, your own password | Still the old password |

> [!IMPORTANT]
> A reinstall gives your server the password shown under **Root Password** in the dashboard, not a password you changed inside the system before. Learn more in [Reinstall or change the operating system](/tutorials/rootserver/dashboard/reinstall-operating-system).

> [!TIP]
> Logging in with SSH keys is even more secure than a password. Learn how to store them in the dashboard in [Add SSH keys](/tutorials/rootserver/dashboard/manage-ssh-keys). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
