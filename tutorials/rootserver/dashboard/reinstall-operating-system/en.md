---
slug: "reinstall-operating-system"
language: "en"
title: "How to Reinstall or Change the Operating System of Your Root Server"
description: "Reinstall your root server in the dashboard, choose a different operating system and know what is deleted and what stays"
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
short_title: "Reinstall Operating System"
sort: 11
related: ["rootserver/dashboard/create-and-restore-backups", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/manage-ssh-keys", "rootserver/dashboard/mount-iso-and-rescue"]
---

With **Reinstall** you reset your root server to a fresh operating system. This helps when your system no longer runs properly, when you want to start over or when you want to use a different operating system, e.g. a newer Linux version. All data on the server is deleted in the process.

> [!CAUTION]
> A reinstall permanently deletes all data, configurations and installed software on your server. Save everything you want to keep beforehand, e.g. with a backup, see [Create and restore backups](/tutorials/rootserver/dashboard/create-and-restore-backups).

## Prerequisites

- Your team role needs the **Reinstall Server** permission. Because it deletes data, it is marked "Can delete data" in the team settings.
- Your server has not expired and is not suspended.
- No other action is running, e.g. a backup.

## Reinstall the server

1. **Open the dialog**\
   Open your server's dashboard. Open the **Actions** dropdown at the top right and select **Reinstall**. Alternatively, click the name of the operating system in the header (tooltip **Change operating system**). The **Reinstall Server** dialog opens.

   ![Open "Actions" dropdown with the "Reinstall" entry highlighted](images/01-aktionen-neu-installieren.en.webp)

2. **Choose an operating system**\
   Choose one of the offered operating systems. Your current operating system is already selected. If you keep it, the same system is installed fresh. If you choose a different one, you switch your operating system.

   !["Reinstall Server" dialog with the data loss warning, the current operating system Debian 13 preselected (1) and the "Yes, reinstall" button (2)](images/02-betriebssystem-waehlen.en.webp)

3. **Read the warning**\
   The dialog points out that all data on the server will be deleted and that the action cannot be undone.

4. **Start the reinstall**\
   Click **Yes, reinstall**. **Cancel** closes the dialog without changing anything.

5. **Wait**\
   The message "Server is being reinstalled" appears. The process takes several minutes. Meanwhile the header shows the notice **Action in Progress** and other actions are locked. Afterwards your server starts automatically.

You can follow the progress under **Actions** in the left sidebar as an entry **Reinstallation**.

## Which operating systems you can choose

Which operating systems are offered depends on your package. Some systems need a minimum configuration, e.g. more memory, storage or cores. If your server does not meet it, the system is greyed out in the dialog. You book more performance via **Change Resources**, see [Change resources and addons](/tutorials/rootserver/dashboard/change-resources-and-addons).

If your currently installed system is no longer compatible with your server's resources, the dialog shows a notice: you can keep using it, but it is no longer available for a reinstall.

## What is deleted and what stays

| Deleted | Kept |
| --- | --- |
| All files, databases, programs and settings on the server | Your IP addresses |
| Users you created in the system | The password under **Root Password** in the dashboard |
| A password you changed inside the system yourself | Your firewall rules from the dashboard |
| Contents of a booked **External Storage** (recreated empty) | Your backups under **Backups** |

After the reinstall you log in on Linux with `root`, on Windows with `Administrator`, and the password shown in the **Overview** under **Root Password**. See [Show or reset the root password](/tutorials/rootserver/dashboard/show-or-reset-root-password).

On Linux systems, the reinstall also writes the SSH keys you selected when ordering back onto the server, as long as their owner still belongs to your team. Learn more in [Add SSH keys](/tutorials/rootserver/dashboard/manage-ssh-keys).

## Error messages

| Message | Meaning |
| --- | --- |
| "Requirements not met" | Your server does not meet the minimum configuration of the chosen system. The message names what is missing. |
| "Invalid operating system" | The chosen system is not available for your product. |
| "No operating system option" | There is no choice of operating systems for your product. Contact support. |
| "Server unavailable" | Another action is running. Try again once it has finished. |

> [!TIP]
> If you want to install a system that is not in the list, you can install it from an ISO image. Learn how in [Mount an ISO and use a rescue system](/tutorials/rootserver/dashboard/mount-iso-and-rescue). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
