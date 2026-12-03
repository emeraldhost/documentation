---
slug: "understand-startup-errors"
language: "en"
title: "How to Understand Startup Errors on Your Game Server"
description: "Understand and fix the dashboard's startup hints: EULA, Java version, memory, disk space and locked actions"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Understand Startup Errors"
sort: 16
related: ["gameserver/use-console", "gameserver/change-resources", "gameserver/use-config-editor", "gameserver/minecraft/fix-server-crashes"]
---

If your game server does not start, the reason is almost always in the **Console**. For some common errors the dashboard reads this output and automatically shows you a dialog with the cause and, where possible, a direct fix. Here you learn which hints exist and what you can do in each case.

## How the automatic hints work

The dashboard watches your server's output as long as you have a page of the dashboard open. If it recognizes a known error message while the server is not running, a dialog opens. You do not have to be on the **Console** page for this.

| Dialog | Cause | Fix in the dialog |
| --- | --- | --- |
| **Accept Minecraft® EULA** | The Minecraft license terms have not been accepted yet. | **Accept** |
| **Unsupported Java version** | The server needs a different Java version. | **Update Docker Image** |
| **Not enough memory** | The server needs more memory (RAM) than it has. | none, hint only |
| **Not enough disk space** | For games installed through Steam, there is not enough free disk space for an installation or update. | none, hint only |

> [!NOTE]
> If you lack the team permission for the fix, the dialog shows this instead of the button: "Only someone with the right permissions in the team can do this. Let the owner or an admin know."

## Accept the Minecraft EULA

A Minecraft server only starts once the EULA has been accepted. The EULA (End User License Agreement) is Mojang's license terms for Minecraft.

1. **Read the terms**\
   In the **Accept Minecraft® EULA** dialog, the **Minecraft® EULA** link takes you to the terms.

2. **Accept**\
   Click **Accept**. The dashboard writes `eula=true` into the file `eula.txt` and restarts your server. You see the message "EULA accepted".

   !["Accept Minecraft® EULA" dialog with the "Minecraft® EULA" link and the "Accept" button highlighted](images/01-eula-akzeptieren.en.webp)

You need the team permissions **File Browser** and **Start & Stop** for this. To accept the EULA by hand, see [Accept the Minecraft EULA](/tutorials/gameserver/minecraft/accept-minecraft-eula).

## Change the Java version

Servers that run on Java, such as Minecraft Java Edition, need a specific Java version depending on the version and server software. If it does not fit, the server does not start.

1. **Choose a Java version**\
   In the **Unsupported Java version** dialog, choose a version under **Select Java version**. The dashboard already suggests a fitting version.

   !["Unsupported Java version" dialog with the suggested version "Java 21" under "Select Java version" (1) and the "Update Docker Image" button (2)](images/02-java-version-waehlen.en.webp)

2. **Apply it**\
   Click **Update Docker Image**. The Java version is switched and your server restarts.

You need the team permissions **Change Version** and **Start & Stop** for this. For Minecraft you can also set the Java version yourself at any time in the **Config Editor**, see [Use the Config Editor](/tutorials/gameserver/use-config-editor).

## Not enough memory

The **Not enough memory** dialog appears when your server needs more memory (RAM) than it has been assigned. Every start fails until you change something. You have two options:

- **Book more memory:** Increase the RAM via **Change Resources**, see [Change resources](/tutorials/gameserver/change-resources).
- **Lower the demand:** Remove plugins or mods you do not need.

You can see how much memory your server has used recently in [View metrics](/tutorials/gameserver/view-metrics).

## Not enough disk space

The **Not enough disk space** dialog appears when an installation or update of a game installed through Steam cannot be completed because your server's storage is full.

1. **Free up space**\
   Delete files you no longer need in the **File Manager**, for example old logs or worlds you no longer use. See [Use the File Manager](/tutorials/gameserver/use-file-browser).

2. **Or add storage**\
   Book more storage via **Change Resources**, see [Change resources](/tutorials/gameserver/change-resources).

3. **Try again**\
   Then start the installation or update again.

> [!TIP]
> While your server is running, the **Overview** warns you in advance in the **Resource usage** box with "Your storage is almost full". **Add storage** takes you straight to the upgrade.

## If you cannot start the server at all

Sometimes the start button is locked or the action is refused although the server itself has no error:

| Display | Meaning | What you can do |
| --- | --- | --- |
| Status **Maintenance** | Work is being done on the host system, actions are temporarily unavailable. | Wait until the maintenance is over. |
| "An operation of the world manager or a config save is running on your server right now." | Start and restart wait until the operation is done. Stopping still works. | Wait until the operation is done. |
| "Action failed" with "The server cannot be reached right now." | The server is not answering at the moment. | Try again in a few minutes. |
| **Server expired** | The runtime has ended, the console is off. After the shown deadline, all data is deleted permanently. | Renew the server in time, see [Renew your game server](/tutorials/gameserver/renew-server). |
| **Your trial time is over** | Your trial server has been stopped. After the shown deadline, it is deleted with all its files. | Convert it into a regular server before then, see [Trial server](/tutorials/general/billing/trial-server). |
| **Server suspended** | Your server has been suspended. | Click **Create ticket** and clarify it with our support. |

If the start button is greyed out without any of these displays, you may lack the team permission **Start & Stop**.

## If no dialog appears

Not every error is detected automatically. In that case, look at the output:

1. **Open the console**\
   Open your server's dashboard and click **Console** in the left sidebar.

2. **Start the server**\
   Start the server and watch the output in the **Live Console**.

3. **Look for the error message**\
   Pay attention to the last lines before the server stops. They often contain words like `Error`, `Exception` or `failed`.

To learn how to use the console, see [Use the console](/tutorials/gameserver/use-console). Some games have their own help pages, for example [Fix Minecraft server crashes](/tutorials/gameserver/minecraft/fix-server-crashes) or [Fix problems on your Arma Reforger server](/tutorials/gameserver/arma-reforger/troubleshoot-server). If you have just changed a lot, a [backup](/tutorials/gameserver/create-backup) or a [reinstallation](/tutorials/gameserver/reinstall-or-update-server) can also help.

If you get stuck, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and paste the error message from the console into it.
