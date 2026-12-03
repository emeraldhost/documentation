---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your Project Zomboid Server"
description: "Add mods to a Project Zomboid server"
tags: []
date: "2025-11-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["project-zomboid"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/project-zomboid/add-admin", "gameserver/project-zomboid/add-savegame", "gameserver/project-zomboid/change-max-players", "gameserver/project-zomboid/change-server-description"]
---

You can install Steam Workshop mods on your server to enhance the gameplay experience.

## Find Workshop ID and Mod ID

1. **Open Steam Workshop**\
   Open the [Steam Workshop for Project Zomboid](https://steamcommunity.com/app/108600/workshop/) and find the desired mod.

2. **Copy Workshop ID**\
   You can find the Workshop ID in the URL of the Workshop page. Copy the number after `?id=`.

   > [!TIP]
   > **Example**\
   > In the URL `https://steamcommunity.com/sharedfiles/filedetails/?id=2392709985`, the Workshop ID is `2392709985`.

3. **Find Mod ID**\
   The Mod ID can be found on the Workshop page in the mod description (often listed as "Mod ID").

## Add mods to the server

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and open the **Mods and maps** section.

3. **Enter Workshop IDs**\
   Enter every Workshop ID as a separate entry in the **Workshop IDs** field.

4. **Enter Mod IDs**\
   Enter the matching Mod IDs in the **Mod IDs** field, also each as a separate entry.

   > [!TIP]
   > **Example**\
   > Workshop IDs: `2392709985` and `2392987599`\
   > Mod IDs: `jiggasGreenfireMelee` and `tsarslib`

5. **Save and restart**\
   Click **Review and save** and choose **Restart**. The mods will be downloaded automatically on startup.

> [!NOTE]
> The two fields write the entries `WorkshopItems=` and `Mods=` into the file `/.cache/Server/ProjectZomboid.ini`. Project Zomboid writes this file back itself when it shuts down. That is why the **Config Editor** stops the server before saving.

> [!TIP]
> If a mod comes with its own map, enter its name in the **Maps** field in the same section, before `Muldraugh, KY`. Otherwise the map is not loaded.

> [!IMPORTANT]
> All players must **subscribe to the same mods** via the Steam Workshop to be able to join the server.
