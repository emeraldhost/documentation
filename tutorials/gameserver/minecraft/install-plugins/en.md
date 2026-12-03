---
slug: "install-plugins"
language: "en"
title: "How to Install Plugins on a Minecraft Java Edition Server"
description: "Install plugins on a Minecraft Java Edition server"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-02"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Install Plugins"
sort: 4
related: ["gameserver/minecraft/increase-slots", "gameserver/minecraft/install-mods", "gameserver/minecraft/join-server", "gameserver/minecraft/kick-ban-players"]
---

You can install plugins on your server to add new features, management tools or gameplay mechanics.

> [!NOTE]
> Plugins only run on plugin servers such as **Paper** or a proxy such as **Velocity**. Vanilla servers do not load plugins. If you want to use mods (Forge, Fabric, etc.) instead, see: [Install Mods](/tutorials/gameserver/minecraft/install-mods).

## Install plugins via the dashboard (recommended)

In the dashboard you install plugins directly on your server. On the **Plugins & Mods** page you search for suitable plugins, pick the version and install them together with their dependencies.

### Prerequisites

- Your team role needs the **Plugins & Mods** permission. Without it, the sidebar entry is grayed out.
- The **Plugins & Mods** entry only exists on Minecraft Java Edition servers.

### Search for a plugin

1. **Open the page**\
   Open your server in the dashboard and click **Plugins & Mods** in the sidebar. On a plugin server the page is called **Plugins**. At the top it names the sources the page offers plugins from, e.g. Modrinth, CurseForge or Hangar.

2. **Search for a plugin**\
   Enter the name, ID or link of the plugin in the **Search** field.

3. **Choose a source**\
   If the page offers several sources, choose under **Source** where to search. If the search finds nothing, the page suggests the other sources as buttons under "Try another source:".

   ![Sidebar of the "Plugins" page with the search term EssentialsX in the "Search" field (1) and the source Modrinth (2), below them "Sort by" and "Categories"](images/01-plugin-suchen.en.webp)

4. **Sort and filter the results**\
   Under **Sort by** choose **Popularity**, **Downloads** or **Recently Updated**. Under **Categories** you narrow the results down further, **Clear all** removes the category selection. **Reset filters** resets search and filters.

Each card shows the name, last update, downloads, author and description. The button with the external link opens the plugin's page at its source.

### Install a plugin

1. **Open the install window**\
   Click **Install** on the plugin you want. The **Install** window opens. On the left you see the plugin's downloads and categories, on the right its versions.

   ![Card of the EssentialsX Chat plugin with last update, downloads, author and description, the "Install" button is highlighted](images/02-plugin-karte.en.webp)

2. **Select a version**\
   Under **Select version** the newest version of the **Release** channel is already selected. The **Search version…** field finds a specific version, the channel switches to **Beta**, **Alpha** or **All channels**. Versions that match your server's Minecraft version carry the **Compatible** label.

3. **Check the dependencies**\
   If the plugin needs other plugins, the window lists them under **Additional Dependencies** with their file size. They are installed automatically, before the plugin itself.

4. **Start the installation**\
   Click **Install**. If there are dependencies, the button names the number of files, e.g. **Install 2 files**.

   !["Install" window of EssentialsX Chat with the newest version marked "Compatible" (1), the additional dependency EssentialsX (2) and the "Install 2 files" button (3)](images/03-plugin-installieren.en.webp)

5. **Wait for the download**\
   The message "Installation started" shows how many files are being downloaded. The plugin's card shows the progress with "Downloading" and finally "Download completed". The files go into the `plugins` folder.

6. **Restart the server**\
   Restart your server so the plugin is loaded.

> [!NOTE]
> You can start up to 10 installations per hour and server; dependencies do not count separately. If a world manager operation or a config save is running on your server, wait until it has finished.

### Missing dependency

If a required dependency has no fitting version, the window shows "A required dependency is missing" with the hint "There is no fitting version of … here. Install it yourself, otherwise the plugin won't load." You can still install the plugin. Then upload the missing dependency yourself as described further down under "Install plugins manually via SFTP".

### Only downloadable at the source

Some authors only allow downloads directly at the source, e.g. on CurseForge. **Install** on the card is then grayed out, and when you hover over it you see "Only downloadable on CurseForge". If a dependency is affected, the **Install** window shows the same hint with the **Open on CurseForge** button. To install the plugin anyway:

![Card of a plugin that only downloads on CurseForge: "Install" is grayed out, the button with the external link to CurseForge is highlighted](images/04-nur-ueber-curseforge.en.webp)

1. **Open the source**\
   Click the button with the external link on the card (for a dependency, **Open on CurseForge** in the hint) and download the file there.

2. **Upload the file**\
   Upload the file to the `plugins` folder in the [File Manager](/tutorials/gameserver/use-file-browser).

   ![File browser in the plugins folder with the file CoreProtect-CE-24.1.jar, the "Upload Files" button is highlighted](images/05-plugins-hochladen.en.webp)

3. **Restart the server**\
   Restart your server.

### Why a plugin cannot be installed

If you search for a project by its ID or link, the page checks whether it runs on your server. If it does not fit, "… cannot be installed here" appears above the results with the reason:

| Hint | Meaning |
| --- | --- |
| "This is a mod for …, not a plugin." | The project is a mod. Your server only runs plugins. |
| "This is not a plugin." | Your server only runs plugins. |
| "This plugin is built for … and does not run on your server." | The plugin is built for different server software. |
| "This source offers no plugins for your server." | The selected source has nothing for your server software. |

If a mod also has a plugin version, the page names it with "There is also a plugin version of it: …". The **Go to …** button searches for it directly, **View on Modrinth** opens it on Modrinth. The hint may also offer a **Switch to …** button that opens the **Change Version** dialog.

If it says "… may not fit your server yet", no version of the plugin is marked for your server's Minecraft version yet. You find older versions in the **Install** window, but they may not run on your server.

If the installation fails, the message "Installation failed" names the reason, e.g. "This file doesn't fit your server's software."

### Vanilla and limbo servers

On a Vanilla server the page shows "Vanilla runs neither plugins nor mods", on a limbo server "… loads neither plugins nor mods". All **Install** buttons are then grayed out.

**Switch to Paper** opens the **Change Version** dialog directly and switches your server to Paper. This needs the **Change Version** permission in your team. How the switch works is explained in [Change Version](/tutorials/gameserver/minecraft/change-version). After the switch the page shows the plugins for your new server software.

![Notice "Vanilla runs neither plugins nor mods", the "Switch to Paper" button is highlighted](images/06-vanilla-umstellen.en.webp)

> [!WARNING]
> Choose **Change version only** in the dialog to keep your files. **Change version + Delete files** deletes all existing files. Create a [Backup](/tutorials/gameserver/create-backup) first.

## Install plugins manually via SFTP

If a plugin is not available in the dashboard, you can also upload it yourself.

### Where can I find plugins?

You can find plugins on the following platforms:

- [Modrinth](https://modrinth.com/plugins)
- [Hangar](https://hangar.papermc.io/)
- [SpigotMC](https://www.spigotmc.org/resources/)
- [Bukkit](https://dev.bukkit.org/bukkit-plugins)

> [!WARNING]
> Only download plugins from trusted sources. Plugins from unknown sources may contain malicious code.

### How do I upload a plugin?

1. **Download the plugin**\
   Download the plugin as a `.jar` file.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and navigate to the `plugins` folder.

3. **Upload the plugin**\
   Upload the `.jar` file to the `plugins` folder.

4. **Restart the server**\
   Restart the server so the plugin is loaded.

> [!TIP]
> After the first start, the plugin usually creates its own folder under `plugins/` with configuration files that you can customize.

## How do I remove a plugin?

1. **Stop the server**\
   Stop the server.

2. **Delete the plugin**\
   Delete the plugin's `.jar` file from the `plugins` folder.

3. **Delete config folder**\
   Optionally delete the associated configuration folder under `plugins/`.

4. **Restart the server**\
   Restart the server.
