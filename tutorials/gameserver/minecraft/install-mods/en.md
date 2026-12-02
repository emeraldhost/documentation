---
slug: "install-mods"
language: "en"
title: "How to Install Mods on Your Minecraft Java Edition Server"
description: "Install mods on a Minecraft Java Edition server"
tags: []
date: "2026-04-12"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Install Mods"
sort: 5
related: ["gameserver/minecraft/improve-performance", "gameserver/minecraft/increase-slots", "gameserver/minecraft/install-plugins", "gameserver/minecraft/join-server"]
---

You can install mods on your server to add new content, mechanics or improvements.

> [!NOTE]
> Mods only work with mod-capable server versions such as **Forge**, **NeoForge**, **Fabric** or **Quilt**. Vanilla or Paper servers do not load mods. If you want to use plugins instead, see: [Install Plugins](/tutorials/gameserver/minecraft/install-plugins).

## Install mods via the dashboard (recommended)

In the dashboard you install mods directly on your server. On the **Plugins & Mods** page you browse mods that match your mod loader and Minecraft version and install them with all required dependencies. Mods that only run in the game (client-side only) are hidden there.

### Prerequisites

- Your team role needs the **Plugins & Mods** permission. Without it, the sidebar entry is grayed out.
- Your server runs on a mod loader such as Fabric, Quilt, Forge or NeoForge.

### Search for a mod

1. **Open the page**\
   Open your server in the dashboard and click **Plugins & Mods** in the sidebar. On a mod server the page is called **Mods**. At the top it names the sources the page offers mods from, e.g. Modrinth and CurseForge, and the mod loader it searches for.

2. **Search for a mod**\
   Enter the name, ID or link of the mod in the **Search** field. If the page offers several sources, choose under **Source** where to search. If the search finds nothing, the page suggests the other sources under "Try another source:".

   !["Mods" page of a Fabric server: the search term Waystones in the "Search" field (1), the source Modrinth (2) and the "Install" button of the Waystones mod (3)](images/01-mod-suchen.webp)

3. **Filter the results**\
   Sort the results under **Sort by** by **Popularity**, **Downloads** or **Recently Updated** and narrow them down further with **Categories**. **Reset filters** resets search and filters. Each card shows the name, last update, downloads, author and description. The button with the external link opens the mod's page.

### Install a mod

1. **Open the install window**\
   Click **Install** on the mod you want. The **Install** window opens.

2. **Select a version**\
   Under **Select version** the newest version of the **Release** channel is already selected. **Search version…** and the channel (**Beta**, **Alpha**, **All channels**) help you find other versions. Versions that match your server's Minecraft version carry the **Compatible** label.

3. **Check the dependencies**\
   If the mod needs other mods, e.g. a library, they are listed under **Additional Dependencies**. They are installed automatically before the mod.

4. **Start the installation**\
   Click **Install**. If there are dependencies, the button names the number of files, e.g. **Install 3 files**.

   !["Install" window of Waystones with the newest version marked "Compatible" (1), the additional dependencies Balm and Fabric API (2) and the "Install 3 files" button (3)](images/02-mod-installieren.webp)

5. **Wait for the download**\
   The message "Installation started" shows how many files are being downloaded. The mod's card shows the progress with "Downloading" and finally "Download completed". The files go into the `mods` folder.

6. **Restart the server**\
   Restart your server so the mod is loaded.

> [!NOTE]
> You can start up to 10 installations per hour and server; dependencies do not count separately. If a world manager operation or a config save is running on your server, wait until it has finished.

> [!TIP]
> You can install complete modpacks via the **Modpacks** page in the sidebar. See [Change Modpack](/tutorials/gameserver/minecraft/change-modpack).

### Missing dependency

If a required dependency has no version that fits your server, the window shows "A required dependency is missing" with the hint "There is no version of … that fits your server. Without it the server won't start, so the install is blocked." **Install** then stays grayed out. Try another version of the mod in that case.

### Only downloadable at the source

If the author only allows downloads directly at the source, e.g. on CurseForge, **Install** is grayed out on the card of the mod. When you hover over it, you see "Only downloadable on CurseForge". If only one of the dependencies is affected, the **Install** window shows the same hint and names them.

1. **Open the source**\
   On the card, click the button with the external link, for a dependency click **Open on CurseForge** in the hint, and download the file there.

   ![Card of the mod PixelschmiedeTweaks from CurseForge and the greyed out "Install" button, the button to the mod page on CurseForge is highlighted](images/03-nur-ueber-curseforge.webp)

2. **Upload the file**\
   Upload the file to the `mods` folder in the [File Manager](/tutorials/gameserver/use-file-browser).

   ![File browser in the mods folder, the "Upload files" button is highlighted](images/04-mods-hochladen.webp)

3. **Restart the server**\
   Restart your server.

### Why a mod cannot be installed

If you search for a project by its ID or link, the page checks whether it runs on your server. If it does not fit, "… can't be installed here" appears above the results with the reason:

| Hint | Meaning |
| --- | --- |
| "This is a mod for …, your server runs …" | The mod is built for a different mod loader. |
| "This is a plugin, not a mod." | Plugins run on Paper, not on your mod loader. |
| "This mod only runs in the game, not on a server." | The mod is meant for the client only. |
| "This source offers no mods for … here." | The selected source has nothing for your mod loader. |
| "This is not a mod." | Only mods for your mod loader are available here. |

If the project is built for different server software, the hint may offer a **Switch to …** button that opens the **Change Version** dialog. This needs the **Change Version** permission in your team.

If it says "… may not fit your server yet", no version of the mod is tagged for your server's Minecraft version yet. You find older versions in the **Install** window, but whether they run on your server is not certain.

If the installation fails, the message "Installation failed" names the reason, e.g. "This file isn't built for your server's Minecraft version."

### Vanilla and limbo servers

On a Vanilla server the page shows "Vanilla runs neither plugins nor mods", on a limbo server "… loads neither plugins nor mods". All **Install** buttons are then grayed out. **Switch to Fabric** opens the **Change Version** dialog directly and switches your server to Fabric. How the switch works is explained in [Change Version](/tutorials/gameserver/minecraft/change-version).

![Hint "Vanilla runs neither plugins nor mods" with the buttons "Switch to Paper" and "Switch to Fabric", "Switch to Fabric" is highlighted](images/05-vanilla-umstellen.webp)

> [!WARNING]
> Choose **Change version only** in the dialog to keep your files. **Change version + Delete files** deletes all existing files. Create a [Backup](/tutorials/gameserver/create-backup) first.

## Add mods manually via SFTP

If a mod is not available in the dashboard, you can also upload it yourself.

### Where can I find mods?

You can find mods on the following platforms:

- [Modrinth](https://modrinth.com/mods)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods)

> [!WARNING]
> Only download mods from trusted sources. Mods from unknown sources may contain malicious code. Make sure the mod is compatible with your Minecraft version and mod loader (Forge, Fabric, etc.).

### Upload a mod

1. **Download the mod**\
   Download the desired mod as a `.jar` file. Make sure it matches your mod loader and Minecraft version.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

4. **Upload the mod**\
   Upload the `.jar` file to the `/mods/` folder.

5. **Start the server**\
   Start your server.

> [!TIP]
> After the first start, most mods create their own folder under `/config/` with configuration files that you can customize.

## Remove a mod

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Delete the mod**\
   Delete the mod's `.jar` file from the `/mods/` folder.

3. **Start the server**\
   Start your server.

> [!NOTE]
> Most mods must be installed on both the server and every player's client. Check the mod description to see if a client-side installation is required.
