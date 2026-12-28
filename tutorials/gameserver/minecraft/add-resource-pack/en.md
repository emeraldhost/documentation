---
slug: "add-resource-pack"
language: "en"
title: "How to Add a Resource Pack to Your Minecraft Java Edition Server"
description: "Add, replace or remove a resource pack on your Minecraft Java Edition server with a download link in the Config Editor"
tags: []
date: "2026-12-28"
visibility: "public"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Resource Pack"
sort: 34
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-server-icon", "gameserver/minecraft/change-motd", "gameserver/minecraft/install-plugins"]
---

A **resource pack** (formerly texture pack) changes the look and the sounds of Minecraft. On the Java Edition you do not upload it to the server: you enter a download link in the **Config Editor**, and Minecraft offers the pack to your players when they join.

> [!NOTE]
> This guide is for the Java Edition. For a Bedrock server, see [Add Behavior and Resource Packs](/tutorials/gameserver/minecraft-bedrock/add-behavior-und-resource-packs).

## Prepare the resource pack

1. **Check the pack**\
   The resource pack has to be a ZIP file and match your Minecraft version. The file `pack.mcmeta` sits at the top level of the ZIP file, not in a subfolder:

   ```text
   pack.zip
   ├── pack.mcmeta
   ├── pack.png
   └── assets/
   ```

   The pack may be at most 250 MB in size, less on older Minecraft versions.

2. **Upload the pack**\
   Upload the ZIP file to a place on the internet that offers direct download links, for example your own web space.

3. **Test the link**\
   Open the link in a private browser window. The download has to start right away, without a login and without a page that shows a download button.

## Enter the resource pack in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Switch to expert mode**\
   Switch to **Expert mode** at the top. **Simple mode** does not show the resource pack settings.

3. **Find the setting**\
   Type `resource-pack` into the **Search name or key** field. The settings **Resource pack (URL)** and **Require resource pack** are in the **General** category.

4. **Enter the link**\
   Enter the download link under **Resource pack (URL)**, for example `https://emerald.game/pack.zip`.

5. **Require the pack (optional)**\
   Turn on **Require resource pack** if all players should use the pack. Players who decline it then cannot join the server. This setting is available from Minecraft 1.17.

   ![Config editor in expert mode with a search for "resource-pack": the "Resource pack (URL)" field with the link https://emerald.game/pack.zip (1) and the "Require resource pack" switch turned on (2)](images/01-ressourcenpaket.en.webp)

6. **Review and save**\
   In the **Unsaved changes** bar at the bottom, click **Review and save**. If your server is stopped, the change is saved right away and applies on the next start.

7. **Restart the server**\
   If your server is running, the **Save changes** dialog opens. Keep the default **Restart** selected under **When saving** and click **Stop, save and start**.

   !["Save changes" dialog, under "When saving" "Restart" is chosen and "No restart" is locked (1), the "Stop, save and start" button (2)](images/02-aenderungen-speichern.en.webp)

> [!WARNING]
> Saving with a restart disconnects all players from the server.

> [!NOTE]
> If you are not the owner of the team, your role needs the **Config Editor** permission, otherwise you do not see the entry in the sidebar.

## Replace or remove the resource pack

- **Replace:** Upload the new version under a new file name, for example `pack-2.zip`, and enter the new link. If the link stays the same, Minecraft may keep using the old version for your players.
- **Checksum:** If `resource-pack-sha1` has a value in your `server.properties`, it no longer matches the new file. Clear it in the Config Editor or enter the SHA-1 checksum of the new file.
- **Remove:** Clear the **Resource pack (URL)** field and turn off **Require resource pack**.

Then save the change via **Review and save** as described above.

## The resource pack does not load

| Problem | Solution |
| ------- | -------- |
| No prompt appears when joining | Check that the link is saved and that the server was restarted afterwards. Also edit the entry in your Minecraft server list: **Server Resource Packs** must not be disabled there. |
| The download fails | Open the link in a private browser window. If the download does not start right away, it is not a direct download link. |
| The pack loads, but nothing changes | Check that `pack.mcmeta` is at the top level of the ZIP file and that the pack matches your Minecraft version. |

> [!TIP]
> If you only want to use a resource pack for yourself, you do not need any setting on the server. Add it in Minecraft under **Options** > **Resource Packs**.
