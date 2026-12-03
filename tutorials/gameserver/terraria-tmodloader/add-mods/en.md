---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your Terraria tModLoader Server"
description: "Step-by-step instructions on how to add mods to your Terraria tModLoader server."
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["terraria-tmodloader"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/terraria-tmodloader/add-admin", "gameserver/terraria-tmodloader/add-savegame", "gameserver/terraria-tmodloader/add-world", "gameserver/terraria-tmodloader/create-backup"]
---

## Prerequisites

- An [SFTP connection](/tutorials/gameserver/establish-sftp-connection) to your server, e.g. with FileZilla or WinSCP

## Steps

1. **Download Mods**\
   Search for and download the desired mods (`.tmod` files) from the official tModLoader website or another trustworthy source.

   > [!WARNING]
   > Please make sure that the mods are compatible with the tModLoader version of your server. Otherwise your game server may no longer start. You set the version in the dashboard in the **Config Editor** in **Expert mode** in the **tModLoader version** field (`latest` for the newest or a fixed version like `v2023.06.25.36`).

2. **Upload Mods**\
   Connect to your server via SFTP and upload the `.tmod` files to the `/mods` folder. If the folder is missing, create it.

3. **Enable Mods**\
   Open the **Config Editor** in the dashboard and add every mod as its own entry in the **Enabled mods** field in the **Mods** section. Enter the internal name of the mod, which is the file name of the `.tmod` file without the extension (e.g. `CalamityMod` for `CalamityMod.tmod`). Save the setting.

   > [!NOTE]
   > The field writes the list into the file `/mods/enabled.json`. If the file is missing, the **Config Editor** creates it when saving. You do not have to create it yourself.

4. **Start Server**\
   Start your Terraria server via the dashboard.
   Connect to your server via the Terraria game and check that the mods have been loaded correctly.

5. **Mods for Players**\
   Make sure that all players who want to join your server have the same mods installed and activated so that they can play on the server without any problems.

That's it! With these steps, you should be able to install and use mods on your Terraria: tModLoader server.
