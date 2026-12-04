---
slug: "fix-server-crashes"
language: "en"
title: "How to Fix Crashes on Your Minecraft Java Edition Server"
description: "Find and fix crashes on a Minecraft Java Edition server"
tags: []
date: "2026-08-20"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Fix Server Crashes"
sort: 32
related: ["gameserver/minecraft/download-world", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/improve-performance"]
---

If your Minecraft Java Edition server suddenly crashes, there is no reason to panic: almost every crash leaves traces in the logs that let you track down the cause. This guide shows you step by step how to narrow down the culprit and fix the problem.

## Crash, lag or startup problem?

Before you start troubleshooting, take a moment to identify what exactly is happening:

- **Crash**: The server suddenly shuts down or restarts on its own. That is what this guide is about.
- **Lag**: The server keeps running, but everything stutters and responds with a delay. In that case, [Improve Performance](/tutorials/gameserver/minecraft/improve-performance) is the right guide for you.
- **Server won't start at all**: If every start fails immediately, take a look at the console in the dashboard. Common causes are a [Minecraft EULA](/tutorials/gameserver/minecraft/accept-minecraft-eula) that has not been accepted yet or a Java version that doesn't match the Minecraft version. For both, the dashboard automatically shows you a dialog, see the next section. If you added your own Java or server arguments shortly before, remove them again, see [Set Java Arguments](/tutorials/gameserver/minecraft/set-java-arguments).

## Automatic dialogs in the dashboard

As long as you have a page of your server's dashboard open, it reads the server's output. If it recognizes one of these error messages while the server is not running, a dialog opens automatically:

| Dialog | Cause | What you can do |
| --- | --- | --- |
| **Accept Minecraft® EULA** | The Minecraft EULA has not been accepted yet. | Click **Accept**. The dashboard writes `eula=true` into the file `eula.txt` and restarts the server. |
| **Unsupported Java version** | The Java version doesn't match your Minecraft version or server software. | Choose a version under **Select Java version** and click **Update Docker Image**. The server then restarts. |
| **Not enough memory** | The server needs more memory (RAM) than it has been allocated. | The dialog is a hint only. See "If the RAM is not enough" further below. |

!["Unsupported Java version" dialog with the "Select Java version" selection set to Java 21 (1) and the "Update Docker Image" button (2)](images/01-java-version-dialog.en.webp)

For **Accept** you need the team permissions **File Browser** and **Start & Stop**, for **Update Docker Image** the permissions **Change Version** and **Start & Stop**. [Understand Startup Errors](/tutorials/gameserver/understand-startup-errors) explains all dialogs in detail.

## Reading the logs

The logs are your most important troubleshooting tool: they almost always tell you why the server crashed.

### Where to find the logs

- **Console**: In the dashboard you can watch the server's output live. The last lines before the crash are usually the crucial ones.
- **Log file**: Open the **File Manager** in the left sidebar or connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection). The `logs` folder contains the file `latest.log` with the complete log of the last start. Older logs sit in the same folder as compressed `.log.gz` files.
- **Crash reports**: For many crashes, the server additionally creates a detailed report in the `crash-reports` folder, with a timestamp in the file name, e.g. `crash-2026-08-20_14.30.05-server.txt`. You can reach this folder through the **File Manager** or via SFTP as well. If there is a file matching the time of your crash, start with it.

![File browser in the logs folder with older logs as .log.gz, the file latest.log is highlighted](images/02-logs-ordner.en.webp)

[Use File Manager](/tutorials/gameserver/use-file-browser) shows how to open and download files in the File Manager.

### How to read a crash report

You don't need to understand Java code to make use of a crash report:

1. **Read the header**\
   At the very top, the `Description:` line names the cause of the error in short form (e.g. `Ticking entity`), and directly below it you find the actual error message (e.g. `java.lang.OutOfMemoryError: Java heap space`).

2. **Skim the stack trace**\
   Below that follows the so-called stack trace: many lines starting with `at`. They show where in the code the error occurred.

3. **Look for plugin and mod names**\
   If the name of one of your plugins or mods appears in the stack trace, you have most likely found the culprit. Continue with the section "Mods and plugins as the cause".

### Typical error messages

| Error message | Meaning | Solution |
| ------------- | ------- | -------- |
| `java.lang.OutOfMemoryError: Java heap space` | The server's memory is full. | See "If the RAM is not enough" further below. |
| `java.lang.UnsupportedClassVersionError` | The Java version doesn't match the Minecraft version. | Choose a matching Java version in the **Unsupported Java version** dialog. Alternatively, choose it in the **Config Editor** in the **Java version** card, click **Save** and restart the server, see [Use Config Editor](/tutorials/gameserver/use-config-editor). |
| `Ticking entity` / `Ticking block entity` | A broken entity or block entity crashes the server while being processed, often caused by mods. | See "If the world is corrupted" further below. |
| `Server attempted to load chunk saved with newer version` | The world has already been loaded with a newer Minecraft version. Downgrading a world is not possible. | Switch back to the newer version ([Change Version](/tutorials/gameserver/minecraft/change-version)) or restore a backup from before the update. |

> [!TIP]
> When you create a support ticket, attach the `latest.log` file or the matching crash report right away. This lets the team help you much faster.

## Keeping the server software up to date

Older server versions contain known bugs, some of which can be triggered deliberately by players. Therefore, keep your server software up to date: open the **Actions** dropdown in your server's header and choose **Change Version**. You can find the individual steps in [Change Version](/tutorials/gameserver/minecraft/change-version).

> [!WARNING]
> Don't update blindly: after a major Minecraft update, your plugins and mods often need an update themselves, otherwise the server crashes precisely **because** of the update. Check the download pages beforehand to make sure all plugins and mods support your target version, and create a [backup](/tutorials/gameserver/minecraft/create-backup).

## Mods and plugins as the cause

Faulty or outdated plugins and mods are the most common cause of crashes by far.

### Checking for known issues

If a plugin or mod name appears in the stack trace, first check its download page ([Modrinth](https://modrinth.com/), [Hangar](https://hangar.papermc.io/), [CurseForge](https://www.curseforge.com/minecraft)):

- Is the plugin or mod compatible with your Minecraft version and your server software?
- Is there a newer version? Your problem is often already fixed there.

### Narrowing down the culprit (binary search)

If the log doesn't point to a clear culprit, you can find it by systematically halving:

1. **Create a backup**\
   First create a [backup](/tutorials/gameserver/minecraft/create-backup) so you can return to the current state at any time.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Create a subfolder**\
   Open the **File Manager** or connect via [SFTP](/tutorials/gameserver/establish-sftp-connection) and create a subfolder inside the `plugins` or `mods` folder, e.g. `disabled`.

4. **Move half of the files**\
   Move half of the `.jar` files into the subfolder. The server only loads files that sit directly in the `plugins` or `mods` folder. Don't delete anything!

   ![File browser in the plugins folder with the new subfolder disabled, the "New Folder" button (1) and the folder disabled (2) are highlighted](images/03-plugins-deaktiviert.en.webp)

5. **Start the server and test**\
   Start the server and check whether the crash still occurs.

6. **Keep halving**\
   If the server still crashes, the culprit is in the active half: move half of those files into the subfolder as well. If the server runs stable, the culprit is in the subfolder: move half of those files back. Repeat this until only one file remains as the culprit.

7. **Fix the culprit**\
   Update the plugin or mod you found, or remove it permanently if there is no update. Afterwards, move all remaining files back.

> [!WARNING]
> On modded servers, the world often depends on the mods: if you remove a mod whose blocks or items are built into the world, that content disappears. This can permanently corrupt the world. Only run the binary search with a recent [backup](/tutorials/gameserver/minecraft/create-backup) at hand.

## If the RAM is not enough

If the crash report shows `java.lang.OutOfMemoryError`, the dashboard opens the **Not enough memory** dialog, or the server mainly crashes when many players are online or many mods are loaded, the server is running out of memory:

- Remove plugins and mods you don't really need. Every single one costs RAM.
- Lower the view distance and optimize the configuration. [Improve Performance](/tutorials/gameserver/minecraft/improve-performance) shows the most effective levers.
- If that isn't enough, your players, plugins and mods simply need more memory. Increase the RAM via **Change Resources** in the header or in the **Actions** dropdown, see [Change Resources](/tutorials/gameserver/change-resources).

## If the world is corrupted

Sometimes the cause lies in the world itself, for example after a crash while saving, or because of a broken entity.

### Fixing ticking entity crashes directly

For a `Ticking entity` crash, the crash report names the entity type and its exact coordinates in the `Entity being ticked` section. After a restart, the server often runs again at first. Remove the broken entity via the console as quickly as possible:

```text
kill @e[type=minecraft:villager,x=123,y=64,z=-45,distance=..3]
```

!["Live Console" card with the start lines of the server, the input with the command kill @e[type=minecraft:villager,x=123,y=64,z=-45,distance=..3] is highlighted](images/04-konsole-kill-entity.en.webp)

> [!WARNING]
> In the console, all commands must be entered without `/`!

Replace the type and coordinates with the values from your crash report. If the server crashes again immediately, restoring a backup remains the safest way.

### Restoring a backup

The most reliable way to deal with a corrupted world: restore a backup from a point in time before the first crash. [Create Backup](/tutorials/gameserver/minecraft/create-backup) shows how creating and restoring backups works.

### A new world as the last resort

If no backup helps either, a new world remains as the last resort. You can find the individual steps in [Delete World](/tutorials/gameserver/minecraft/delete-world).

> [!IMPORTANT]
> When you delete the world, all builds, inventories and progress are lost irrevocably. Create a [backup](/tutorials/gameserver/minecraft/create-backup) beforehand in case you need the old world again later.

## If nothing helps

You have checked the logs, narrowed down plugins and mods, and ruled out the world, and the server still crashes? Then create a support ticket and attach the `latest.log` file as well as the most recent crash report from the `crash-reports` folder. This way, the team can look into the crash directly.
