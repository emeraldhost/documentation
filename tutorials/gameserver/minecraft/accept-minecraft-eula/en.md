---
slug: "accept-minecraft-eula"
language: "en"
title: "How to Accept the Minecraft EULA on Your Minecraft Java Edition Server"
description: "Accept the Minecraft EULA directly in the dashboard or via the eula.txt file in the File Manager"
tags: []
date: "2024-01-12"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Accept Minecraft EULA"
sort: 1
related: ["gameserver/use-file-browser", "gameserver/use-console", "gameserver/minecraft/join-server", "gameserver/minecraft/change-version"]
---

Your Minecraft server only starts once the **Minecraft® EULA** has been accepted. The dashboard recognizes the matching message in the console and offers to accept the EULA with one click. Alternatively, you change the `eula.txt` file yourself in the **File Manager**.

## Prerequisites

- You need the **File Browser** and **Start & Stop** permissions in your team. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Accept the EULA in the dashboard

1. **Start the server**\
   Open your server's dashboard and click **Start** in the header.

2. **Wait for the dialog**\
   When your server reports `You need to agree to the EULA in order to run the server` in the console, the **Accept Minecraft® EULA** dialog opens automatically. This happens on every page of your server's dashboard while the server is not running.

3. **Read the EULA**\
   The **Minecraft® EULA** link in the dialog opens the EULA text in a new tab.

4. **Accept the EULA**\
   Click **Accept**. This means you agree to the Minecraft® EULA. The dashboard writes `eula=true` to the `eula.txt` file and restarts your server. You see the message "EULA accepted" with the note "Server is restarting...".

   !["Accept Minecraft® EULA" dialog with the notice and its "Minecraft® EULA" link (1) and the "Accept" button (2)](images/01-eula-dialog.en.webp)

**Cancel** closes the dialog without changing anything. Your server then stays stopped.

> [!NOTE]
> If you lack one of the two permissions, the dialog only shows the notes "The server only starts once the Minecraft® EULA has been accepted." and "Only someone with the right permissions in the team can do this. Let the owner or an admin know." Instead of **Accept**, there is only **Close**.

## Accept the EULA in the File Manager

If the dialog does not appear, you change the file by hand.

1. **Open the File Manager**\
   Open your server's dashboard and click **File Manager** in the left sidebar.

2. **Open the file**\
   In the top folder, double-click the `eula.txt` file. If it is missing, start your server once with **Start** so it creates the file. The **Edit File** dialog opens with a code editor.

3. **Change the value**\
   Change the line `eula=false` to `eula=true`.

4. **Save the file**\
   Click **Save** or press `Ctrl+S`.

   !["Edit File" dialog with the file eula.txt, the line eula=true (1) and the "Save" button (2) are highlighted](images/02-eula-txt.en.webp)

5. **Start the server**\
   Click **Start** in the header.

> [!TIP]
> Once your server is running, you are ready to go. To learn how to connect, see [Join a Minecraft server](/tutorials/gameserver/minecraft/join-server). For more on the editor and the other features, see [Use the File Manager](/tutorials/gameserver/use-file-browser).
