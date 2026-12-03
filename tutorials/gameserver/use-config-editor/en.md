---
slug: "use-config-editor"
language: "en"
title: "How to Use the Config Editor for Your Game Server"
description: "Change server settings in the Config Editor, with simple mode, expert mode, search and raw files"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Use Config Editor"
sort: 7
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/use-file-browser", "gameserver/minecraft/change-version"]
---

With the **Config Editor**, you change your server's settings directly in the dashboard, without having to download and edit configuration files via SFTP. Each setting is shown with a short explanation, its default value and the allowed range.

> [!NOTE]
> This guide uses a Minecraft server as an example. Which categories, settings and files you see in the Config Editor depends on the game and the server software. The Config Editor is only available for games we have set it up for.

## Open the Config Editor

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Select the Config Editor**\
   Click **Config Editor** in the left sidebar.

If you are not the owner of the team, your role needs the **Config Editor** permission, otherwise you do not see the entry. To edit files in raw format, you also need the **File Browser** permission. You can only change the **Java version** with the **Change Version** permission.

## Simple mode and expert mode

In the Config Editor, you use a toggle to switch between two views:

| Mode | Content |
| ---- | ------- |
| **Simple mode** | The most important settings of your server, each with a short explanation. |
| **Expert mode** | All settings, start variables and the configuration files in raw format. Next to every name is the key from the file. Depending on the game, some start variables are read-only. |

![Header of the config editor with the switch between "Simple mode" and "Expert mode" highlighted](images/01-einfacher-modus-expertenmodus.en.webp)

In simple mode, a hint tells you that expert mode contains more settings, start variables and raw files. Click **Switch to expert mode** to switch directly.

> [!TIP]
> For most changes, **Simple mode** is enough. You only need **Expert mode** if you cannot find a setting there or want to edit a file in raw format.

## Categories

On the left under **Settings**, the settings are sorted into categories. On a Minecraft server, these are for example:

- **General**
- **Server icon**
- **World**
- **Gameplay**
- **Players and access**
- **Network and performance**
- **Server software** (expert mode only)
- **Java version**
- **More settings**

Other games show different categories.

## Players and permissions

For some games you also find the entry **Players and permissions** on the left. There you maintain player lists such as an admin list or ban list and, depending on the game, permission groups. If the lists are maintained on the players page, the entry is called **Manage players** and takes you there via **Open players page**. Learn more in [Manage players](/tutorials/gameserver/manage-players).

## Find settings

Use the search field at the top to find a setting quickly. In **Simple mode** you search for the displayed name, e.g. "view distance". In **Expert mode** the field is called **Search name or key**. There you also find settings by the key under which they are stored in the configuration file, e.g. `view-distance`.

For each setting, the Config Editor shows you:

- **Label:** the name of the setting, e.g. **Server message (MOTD)** or **Maximum players**.
- **Key:** a badge with the name from the file, e.g. `motd`, `max-players`, `online-mode` or `hide-online-players`.
- **Description:** a short explanation of what the setting does.
- **Default:** the default value, shown as **Default:**, and, if available, the allowed range.

![Config editor in expert mode with "view-distance" in the "Search name or key" field (1) and the "View distance" setting with the view-distance key badge, the description and the default value with its range (2)](images/02-einstellung-suchen.en.webp)

Some settings also carry a badge:

| Badge | Meaning |
| ----- | ------- |
| **Read only** | Set by the panel on start and cannot be changed here. On Minecraft, this is e.g. the **Game port** (`server-port`). |
| **Start variable** | Passed to your server as a start variable. |
| **New world required** | The change only takes effect in a newly created world. |
| **Resets progress** | The change resets saves or progress. |
| **Game rule** | On Minecraft, a game rule of the world that we set via `/gamerule` after the start. |

> [!TIP]
> On Minecraft, you edit the MOTD with its own editor: you have two lines, buttons for colors and formatting (**Bold**, **Italic**, **Underline**, **Strikethrough**, **Reset**), and under **Preview in the server list** you immediately see how your server looks in the server list.

## Raw files in expert mode

In expert mode, you also find the **Files** list on the left. On a Minecraft server, these are for example:

- `server.properties`
- `paper-global.yml`
- `paper-world-defaults.yml`
- `spigot.yml`
- `bukkit.yml`

![Left column of the config editor in expert mode with the categories under "Settings" (1) and the "Files" list with server.properties, paper-global.yml, paper-world-defaults.yml, spigot.yml and bukkit.yml (2)](images/03-kategorien-und-dateien.en.webp)

Files that do not exist on your server yet are marked **Not created yet**. Many files are only created by your game on its first start. The Config Editor then tells you that the file does not exist yet and shows the **Start server** button. As soon as the file has been created, it loads the settings automatically.

You save changes to a raw file together with the other settings via **Review and save**. If a file contains a syntax error, the Config Editor shows the affected line and locks the settings of this file until it is free of errors again.

## Save changes

Your server reads its settings on start only. That is why the Config Editor asks you how to handle the running server when you save.

1. **Change settings**\
   Adjust the values you want. The **Unsaved changes** bar appears at the bottom. **Discard** undoes all changes.

2. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens with every changed value, old and new.

3. **Choose how to save**\
   Under **When saving**, choose what should happen:

   | Option | What happens |
   | ------ | ------------ |
   | **Restart** | The server is stopped, the changes are saved and the server starts again right away. This is the default. |
   | **Keep stopped** | The server is stopped and the changes are saved. It stays off until you start it. |
   | **No restart** | The server keeps running. The changes take effect after the next restart, which you trigger yourself. |

4. **Confirm**\
   Depending on your choice, click **Stop, save and start**, **Stop and save** or **Save**. The bar shows the progress, e.g. **Stopping the server**, **Saving your changes** and **Starting the server**.

   !["Save changes" dialog with the changed "Maximum players" setting from 20 to 30 (1), the options under "When saving" (2) and the "Stop, save and start" button (3)](images/04-aenderungen-speichern.en.webp)

If your server is already stopped, there is no dialog: the changes are saved directly and apply on the next start.

> [!NOTE]
> **No restart** is not possible if you changed a file that your game overwrites itself when it stops. The dialog then tells you so. If you chose **No restart**, the **Restart needed** hint reminds you that the changes only take effect after the next restart.

> [!WARNING]
> Invalid values can keep the server from starting. Only change settings whose meaning you know, and create a [backup](/tutorials/gameserver/create-backup) before larger changes.

While the Config Editor is saving, you cannot start or restart your server. Stopping remains possible.

## Change the Java version

On Minecraft, **Java version** lets you choose the Java version your server starts with. The matching version is marked **recommended**. Select the version and click **Save**. Then restart your server so it runs on the new Java version.

!["Java version" card in the config editor with Java 21 selected, its "recommended" badge and the "Save" button (1)](images/05-java-version.en.webp)

## Server no longer starts after a change

If your server no longer starts after a change, check the **Console** for the error message. Then reset the setting you changed last to the default value shown in the Config Editor and start your server again. For help with common startup errors, see [Understand startup errors](/tutorials/gameserver/understand-startup-errors).
