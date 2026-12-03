---
slug: "add-world"
language: "en"
title: "How to Add a World to Your Terraria tModLoader Server"
description: "Step-by-step instructions on how to add a world to your Terraria tModLoader server."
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
short_title: "Add World"
sort: 4
related: ["gameserver/terraria-tmodloader/add-mods", "gameserver/terraria-tmodloader/add-savegame", "gameserver/terraria-tmodloader/create-backup", "gameserver/terraria-tmodloader/download-savegame"]
---

## Requirements

- An [SFTP connection](/tutorials/gameserver/establish-sftp-connection) to your server

## Steps

1. **Open SFTP Client**\
   On the left you see your local files, on the right the files of your server.

2. **Find Local World**\
   Search for the corresponding Terraria world file on your computer (left side).

3. **Transfer World Data**\
   Select the folder `/saves/Worlds` on the server side (right side). Upload the `.wld` file and, if present, the `.twld` file with the same name.
   Simply drag your local world file to the right area (server side) or right-click on it and select "Upload".
   Wait until the world has been transferred to the server.

4. **Select Uploaded World**\
   Go to the **Config Editor** in your server's dashboard and enter the file name of your world without `.wld` in the **World name** field in the **World** section. Up to 20 characters made of letters, digits, `_` and `-` are allowed. Save the setting.

5. **Restart Server**\
   Restart the server and check that your world is loading correctly.

Now you can enjoy your Terraria world! With these steps you should be able to successfully transfer your Terraria world to the Terraria: tModloader.
