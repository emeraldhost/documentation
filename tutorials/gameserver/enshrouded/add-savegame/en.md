---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Enshrouded Server"
description: "Step-by-step instructions on how to add a savegame to your Enshrouded server."
tags: []
date: "2024-03-05"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/enshrouded/add-admin", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded has exactly one world per server. If you want to keep playing your own world from singleplayer or from another server, it replaces the world of your server. The easiest way is the **Worlds** page in the dashboard.

> [!WARNING]
> The uploaded world completely replaces the current world of your server. Create a [backup](/tutorials/gameserver/enshrouded/create-backup) first if you want to keep the current world.

## Find your world on your PC

Your singleplayer worlds are stored on your PC in this folder:

```text
%USERPROFILE%\Saved Games\keen games\Enshrouded\default
```

A world is a file ending in `.ksd` there.

## Upload the world in the dashboard

1. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

2. **Choose Replace**\
   Click **Replace** on the card of your world. The **Replace world** dialog opens.

3. **Choose the file**\
   Choose your `.ksd` file or drag it into the **Drop the file here** field. A `.zip` containing the file works too.

4. **Confirm the replacement**\
   Decide whether the dashboard creates a backup first and starts the server again afterwards, and confirm. If your server is running, the dashboard stops it briefly for this.

You do not need to rename the file: on the server Enshrouded only loads the file `world0.ksd`, so the dashboard renames every uploaded `.ksd` file to that name automatically. Afterwards you can only get the previous world back from a backup.

> [!NOTE]
> **World from Early Access**\
> You can also upload an older world in the old format (files such as `3ad85aea` and `3ad85aea_info`), ideally with all of its files in one `.zip`. The server converts it to the new format on its next start. This takes one to two minutes.

You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds).

## Upload the world via SFTP

If your world is larger than the upload limit, upload it via SFTP.

1. **Stop the server**\
   Stop your server via the dashboard. A running server would overwrite your upload when it saves.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Rename and upload the file**\
   Rename your `.ksd` file to `world0.ksd` and upload it to the `savegame` folder, replacing the existing `world0.ksd`.

4. **Start the server**\
   Start your server. It now loads your world.
