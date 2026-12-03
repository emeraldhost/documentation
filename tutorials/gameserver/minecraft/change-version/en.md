---
slug: "change-version"
language: "en"
title: "How to Change the Version on a Minecraft Java Edition Server"
description: "Change the Minecraft version, server platform and build of a Minecraft Java Edition server in its dashboard"
tags: []
date: "2023-10-16"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Version"
sort: 3
related: ["gameserver/create-backup", "gameserver/minecraft/change-modpack", "gameserver/minecraft/install-plugins", "gameserver/minecraft/install-mods", "gameserver/use-config-editor"]
---

With the **Change Version** dialog, you switch your Minecraft Java Edition server to another Minecraft version, another server platform (e.g. Paper or Fabric) or another build. The chosen version is then reinstalled on your server.

> [!WARNING]
> No backup is created automatically when you change the version. Create a backup yourself first, see [Create a backup](/tutorials/gameserver/create-backup). Going back to an older Minecraft version can damage your world.

## Prerequisites

- A Minecraft Java Edition server. The **Change Version** dialog does not exist for other games.
- The team permission **Change Version** if you manage the server in a team. It is marked "Can delete data".
- Your server is neither expired nor suspended. In that state, the dialog is not available.

## Open Change Version

You can reach the **Change Version** dialog in your server's dashboard in several ways:

- In the header, click the **Change Version** icon (branch icon).
- In the header, click the Minecraft version shown there. A pencil icon appears next to it when you hover over it.
- Open the **Actions** dropdown and choose **Change Version**.
- In the **Overview**, in the **Server Information** box, click the version or the pencil icon in the **Version** row. If your server has not reported a version yet, it shows "Not reported yet".

![Header of the management page with the "Change Version" icon (1) and the shown version Paper 1.21.10 (2)](images/01-version-aendern-oeffnen.en.webp)

Depending on the situation, the **Plugins & Mods** page offers you a **Switch to …** button with the name of a platform. It opens the same dialog with the matching platform already selected.

## Choose the new version

> [!IMPORTANT]
> The dialog does not start with your server's current setting. In every step, the first entry of the list is selected at first. Check each step before you click **Next**, otherwise you may switch the platform or the version without noticing.

1. **Choose the server platform**\
   In the **Server Platform** step, choose the server software you want to use, e.g. Vanilla, Paper or Fabric. The selection of platforms can change over time. If a platform is marked with a warning icon, it is considered experimental or deprecated. Hover over the icon to see the note.

   !["Change Version" dialog, "Server Platform" step: the platform Paper (1) and the "Next" button (2) are highlighted](images/02-server-plattform.en.webp)

   > [!NOTE]
   > Plugins run on plugin platforms such as Paper or Spigot, mods run on mod loaders such as Fabric, Forge or NeoForge. If you switch the platform, your existing plugins or mods may no longer work.

2. **Choose the release channel**\
   In the **Release Channel** step, choose between **Stable (recommended)** and **Snapshot (experimental)**. For a regular server, **Stable (recommended)** is the right choice.

3. **Choose the Minecraft version**\
   In the **Minecraft Version** step, choose the version you want. You can search the list, e.g. for `1.21`.

   !["Change Version" dialog, "Minecraft Version" step: the list is searched for 1.21, the first entry 1.21.11 is highlighted](images/03-minecraft-version.en.webp)

4. **Choose the build**\
   In the **Build** step, choose the build of the server software. Next to **Latest (recommended)**, which also shows the build number (e.g. **Latest (recommended): Build #132**), you find older builds as **Build #** with a number. **Latest (recommended)** gives you the newest build of the chosen version.

5. **Review your selection**\
   In the **Review** step, **Summary of changes** shows your selection for **Server Platform**, **Release Channel**, **Minecraft Version** and **Build**. If something is wrong, use **Back** to return to that step.

6. **Choose a reinstall option**\
   Under **Reinstall options**, you decide what happens to the files on your server:

   - **Change version only** (preselected): Your files are kept, the chosen version is installed over them.
   - **Change version + Delete files**: All files on the server are deleted, then the chosen version is installed from scratch.

   !["Change Version" dialog, "Review" step: the summary with Paper, Stable (recommended), 1.21.11 and Latest (recommended): Build #132 (1) and the preselected "Change version only" option (2)](images/04-ueberpruefung.en.webp)

   > [!CAUTION]
   > With **Change version + Delete files**, you lose all files on the server, including your worlds, plugins, mods and configurations. This can only be undone with a backup you created beforehand.

7. **Apply the changes**\
   Click **Apply Changes**. The dialog points out with **Warning: Server restart required** that changing the version requires a restart. Below it, the note **Backup recommended** advises you to create a backup before changing the version. You see both notes when you scroll down in this step.

   !["Change Version" dialog, "Review" step scrolled to the end: the notes "Warning: Server restart required" and "Backup recommended", the "Apply Changes" button is highlighted](images/05-aenderungen-anwenden.en.webp)

## What happens after you apply

- Instead of the dashboard, you see the message "Your new version is being installed". The chosen version is being set up, which usually takes a few minutes. As soon as everything is done, the page continues on its own.
- If the chosen version needs a different Java version, the dashboard switches your server's Java version to a matching one automatically.
- If a modpack was installed, the dashboard no longer links it to your server after the version change, and the **Modpacks** page no longer shows a **Currently Installed Modpack**. With **Change version only**, the modpack's files stay on the server; with **Change version + Delete files**, they are deleted. To install a modpack again, see [Change modpack](/tutorials/gameserver/minecraft/change-modpack).
- You set the Minecraft version, platform and build only in this dialog. The **Config Editor** has no fields for them.

## Change the Java version manually

If you need a Java version other than the one set automatically, e.g. for an older modpack, change it in the **Config Editor**. This also requires the **Change Version** permission.

Every later version change switches the Java version back to the matching one. Set a manually chosen Java version again afterwards.

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Choose the Java version**\
   In the **Java version** card, choose the version you want. The version your Minecraft version needs is marked **recommended**.

   !["Java version" card in the config editor, the selection "Java 21 recommended" and the "Save" button are highlighted](images/06-java-version.en.webp)

3. **Save and restart**\
   Click **Save**. The message "Saved. Restart your server so it runs on the new Java version." appears. Restart your server.

> [!TIP]
> If the dashboard detects an unsuitable Java version in the console during startup, the **Unsupported Java version** dialog opens. Choose a version under **Select Java version** and click **Update Docker Image**. Your server is then restarted. In a team, this requires the **Change Version** and **Start & Stop** permissions.

## When the version cannot be changed

- You can change the version at most 10 times per hour.
- While a config change is being saved or a world action is running on your server, the version change is refused. Wait until it has finished and try again.

> [!TIP]
> After switching the platform, install matching extensions with [Install plugins](/tutorials/gameserver/minecraft/install-plugins) or [Install mods](/tutorials/gameserver/minecraft/install-mods). If something does not work, open a support ticket in the dashboard.
