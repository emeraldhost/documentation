---
slug: "use-vnc-console"
language: "en"
title: "How to Use the VNC Console of Your Root Server"
description: "Open the VNC console of your root server and log in even without SSH, e.g. after a lockout or for an installation"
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
short_title: "Use VNC Console"
sort: 2
related: ["rootserver/dashboard/overview-and-power", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/mount-iso-and-rescue", "rootserver/basic-configuration/secure-ssh-access"]
---

With the **Console** in the dashboard you see the screen of your root server directly in your browser and can operate it with keyboard and mouse, as if you were sitting in front of it. The console uses VNC, a method for controlling a screen remotely. It runs through the host system and not through your server's network, so you can reach your server even when SSH no longer works.

## When the console helps

- **You locked yourself out**\
  E.g. through a firewall rule, a broken SSH configuration or a changed SSH port. Through the console you can still log in and undo the change.
- **You install an operating system from an ISO**\
  You operate the installer through the console, see [Mount an ISO and use a rescue system](/tutorials/rootserver/dashboard/mount-iso-and-rescue).
- **You want to see what happens during startup**\
  If your server does not start properly, the console shows you the messages while it boots.

## Open the console

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Start the console**\
   Click the screen icon **Console** in the header. The console opens in its own browser window.

   ![Status bar of a rootserver with the monitor icon "Console" highlighted](images/01-konsole-oeffnen.en.webp)

3. **Log in**\
   Click into the console window and log in. On Linux the user is `root`, on Windows `Administrator`. You find the password in the **Overview** under **Root Password**, see [Show or reset the root password](/tutorials/rootserver/dashboard/show-or-reset-root-password).

> [!NOTE]
> The console opens as a pop-up window. If no window appears, allow pop-ups for emeraldhost.de in your browser and click **Console** again.

> [!TIP]
> Your server's keyboard is set to the German layout. If you use a different keyboard layout, check carefully that the right characters arrive, especially for passwords with special characters.

## Requirements and limits

- Your team role needs the **VNC Console** permission. It grants full access to the server, which is why it is marked "Full server access" in the team settings.
- If your server is suspended, the **Console** icon is greyed out. If it has expired, the dashboard sends you back to the **Overview** until you renew it.
- The console shows your server's screen. It does not replace an SSH connection for daily work, see [Connect to your Linux server](/tutorials/rootserver/linux/connect-to-linux-server).

## Troubleshooting

If you see the message "The VNC console is currently unavailable. Please try again in a moment." instead of the console, the host system did not answer. Close the window and open the console again after a moment. If the message stays, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.

> [!TIP]
> If you locked yourself out via SSH, check your SSH settings after logging in through the console. Learn how to set up access securely in [Secure SSH access](/tutorials/rootserver/basic-configuration/secure-ssh-access).
