---
slug: "change-modpack"
language: "en"
title: "How to Change the Modpack on a Minecraft Java Edition Server"
description: "Install a modpack from CurseForge or Modrinth on your Minecraft Java Edition server, switch its version or uninstall it again"
tags: []
date: "2023-10-16"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Modpack"
sort: 6
related: ["gameserver/minecraft/install-mods", "gameserver/minecraft/change-version", "gameserver/minecraft/create-backup", "gameserver/minecraft/join-server"]
---

A modpack is a ready-made collection of mods and settings. On the **Modpacks** page in your server's dashboard you search for modpacks from CurseForge and Modrinth, install them, switch between their versions or uninstall them again.

> [!WARNING]
> Installing, switching the version and uninstalling set up your server again every time. All files on the server are deleted in the process, including your worlds, plugins and configurations. This cannot be undone and no automatic backup is made. So create a [backup](/tutorials/gameserver/create-backup) first.

## Prerequisites

- A Minecraft Java Edition server that shows the **Modpacks** entry under **Management** in the left sidebar.
- The team permission **Modpacks**. Without it the entry is greyed out. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).
- Your server is not suspended. On a suspended server **Install** and **Uninstall** are disabled.
- Per server you can install a modpack up to 5 times within one hour and, separately, uninstall up to 5 times.

## Install a modpack

1. **Open the Modpacks page**\
   Open your server's dashboard and click **Modpacks** under **Management** in the left sidebar.

2. **Search for a modpack**\
   Narrow down the selection with the filters on the left. On a phone you show them with the **Filters** button.

   - **Search**: name, ID or link of the modpack
   - **Source**: CurseForge or Modrinth
   - **Game Version**: a specific Minecraft version or **All Versions**
   - **Mod Loader**: **All Loaders**, Forge, Fabric, Quilt or NeoForge
   - **Sort by**: **Popularity**, **Downloads**, **Recently Updated** or **Name**
   - **Categories**: filter modpacks by topic, **Clear all** removes the selection

   **Reset filters** resets all filters. The list loads more results automatically as you scroll.

   !["Modpacks" page with the search term "Create" in the "Search" field (1), the source CurseForge (2) and the "View Details" button of the "All of Create" modpack (3)](images/01-modpack-suchen.en.webp)

3. **Open the details**\
   Click **View Details** on the modpack you want. The **Install Modpack** window opens. On the left you see the downloads, the last update and the number of versions.

4. **Select a version**\
   On the right under **Select version** there is a separate tab for each mod loader of the modpack. The loader with the most versions is open, and the first version in the list is already selected. At first the list shows versions of the **Release** channel, or the first available channel if the modpack has no releases. With the selector next to **Search version…** you switch to **All channels** or to **Beta** and **Alpha** if the modpack has such versions. For each version you see the name, the Minecraft version, the file size, the date and the downloads. Versions marked **Matches your server** belong to the Minecraft version currently running on your server.

5. **Click Install**\
   Click **Install** at the bottom right.

   !["Install Modpack" window of "All of Create" with the NeoForge tab (1), the selected version v2.9 marked "Matches your server" (2) and the "Install" button (3)](images/02-modpack-installieren.en.webp)

6. **Confirm the installation**\
   The **Confirm Installation** dialog opens with the hint "Installing a modpack will trigger a REINSTALLATION of your server!". Below it says:

   - "ALL existing server data will be DELETED"
   - "The server will be set up again with the modpack"
   - "This process is NOT reversible"
   - "Create a backup first if you want to keep any of it"

   Click **Yes, install modpack** to continue, or **Cancel**.

   !["Confirm Installation" dialog with the four notes on the reinstallation, the "Yes, install modpack" button is highlighted](images/03-installation-bestaetigen.en.webp)

A message confirms the start, and the page reloads after about two seconds. While the server is being set up again, your dashboard shows "Your server is being set up again" and "The modpack change is being applied. Depending on the modpack this takes a few minutes." As soon as everything is done, it continues on its own. Depending on the notification settings, the team owner also receives the notification "Modpack installation started".

During the installation the following happens:

- All files on your server are deleted.
- Server platform, Minecraft version and build are switched to the mod loader and Minecraft version of the modpack. If your server's Java version does not fit, it is adjusted as well.
- The server is set up again with the modpack.

Afterwards the **Modpacks** page shows the **Currently Installed Modpack** box at the top with the name and version of the modpack, and the platform and Minecraft version below.

If the modpack ships a file with Java arguments, e.g. `user_jvm_args.txt` on Forge, your server uses it automatically on start. Learn more in [Set Java Arguments](/tutorials/gameserver/minecraft/set-java-arguments).

## Switch to another version of the modpack

A version switch works exactly like an installation and also deletes all files on the server.

1. **Search for the modpack**\
   Search for your modpack on the **Modpacks** page and click **View Details**.

2. **Choose another version**\
   Choose the new version under **Select version**.

3. **Install and confirm**\
   Click **Install** and confirm with **Yes, install modpack** in the **Confirm Installation** dialog.

> [!NOTE]
> If you later change the Minecraft version with **Change Version**, the installed modpack is removed in the process. Learn more in [Change version](/tutorials/gameserver/minecraft/change-version).

## Uninstall the modpack

1. **Click Uninstall**\
   At the top of the **Modpacks** page, click **Uninstall** in the **Currently Installed Modpack** box.

   !["Currently Installed Modpack" box with "All of Create - All of Create 1.21.1 - v2.9", NEOFORGE and 1.21.1, the "Uninstall" button is highlighted](images/04-installiertes-modpack.en.webp)

2. **Read the notes**\
   The **Uninstall Modpack** dialog opens with the hint "Uninstalling the modpack will trigger a REINSTALLATION of your server!". Below it says:

   - "The modpack will be removed"
   - "All files on the server will be deleted, including worlds, plugins and configuration"
   - "The server will be reset with the base installation"
   - "Minecraft version and server type will be preserved"
   - "Create a backup first if you want to keep any of it"

3. **Confirm the uninstall**\
   Click **Yes, uninstall modpack** to continue, or **Cancel**.

   !["Uninstall Modpack" dialog with the five notes on the reinstallation, the "Yes, uninstall modpack" button is highlighted](images/05-modpack-deinstallieren.en.webp)

A message confirms the start, the page reloads after about two seconds and your server is set up again. Server platform and Minecraft version stay as the modpack set them.

> [!CAUTION]
> Uninstalling also deletes all files on your server before it is set up again, including your worlds, plugins and configurations. Create a [backup](/tutorials/gameserver/create-backup) first.

## Install the modpack locally as well

To connect to your server, you also need the modpack on your PC. The **You also need the modpack locally** box in the **Install Modpack** window points this out (it is hidden on phones):

- Install modpacks from CurseForge in the CurseForge launcher as well.
- Install modpacks from Modrinth in the Modrinth App as well.

Choose the same version there as on your server. This applies to every player who wants to join your server: everyone needs the modpack in the same version as your server. Then connect with your server IP. To learn how, see [Join server](/tutorials/gameserver/minecraft/join-server).

## Troubleshooting

- **"No modpacks found"**\
  The selected source has no results for your search. Under "Try another source:" you switch to the other source with one click. Or change the search term and filters.

- **"Only downloadable on CurseForge"**\
  The author only allows downloading the modpack directly on CurseForge. It cannot be installed on your server then, and **Install** stays greyed out.

- **"No versions available"**\
  The modpack has no versions that can be installed on a server. Choose another modpack.

- **"The modpack could not be installed. Please try again in a moment."**\
  The installation could not be started. Depending on the notification settings, the team owner then receives the notification "Modpack installation failed". Try again after a short while. When uninstalling, the message reads "The modpack could not be removed. Please try again in a moment."

- **"An operation of the world manager or a config save is running on your server right now."**\
  Wait until this operation has finished, then start the installation or uninstall again.

- **"Too many attempts."**\
  You have reached the hourly limit for installs or uninstalls. The message tells you when you can try again.

- **"The installation did not work"**\
  An error occurred while the server was being set up again. Start the installation again or click **Contact support**.

If something does not work, open a support ticket in the dashboard.
