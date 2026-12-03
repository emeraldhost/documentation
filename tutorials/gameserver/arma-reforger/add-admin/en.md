---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Arma Reforger Server"
description: "Add another admin to an Arma Reforger server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/add-savegame", "gameserver/arma-reforger/become-admin", "gameserver/arma-reforger/download-savegame"]
---

You can add other players as permanent admins. You do this in the dashboard in the **Config Editor** in the **Admins without password** list. The list writes the `admins` entry in the `game` section of the `config.json`.

You enter the player's IdentityId or SteamID64. The `#id` chat command in game and the server log show you the IdentityId. If the player plays via Steam, the SteamID64 works too.

> [!TIP]
> Here you can find a guide on how to find your [SteamID64](/tutorials/gameserver/steamid64-find-out).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and switch to the **Players and permissions** area.

3. **Add admin**\
   Enter the player's IdentityId or SteamID64 in the **Admins without password** list and click **Add**. For more admins, repeat this step. The list can contain at most 20 entries.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The list only takes effect after a server restart. The players entered here get permanent admin rights and do not need the admin password for it.

## Structure of the entry

In the `config.json`, the list looks like this:

```json
"game": {
  "admins": [
    "76561198012345678",
    "76561198087654321"
  ]
}
```

If you edit the `config.json` yourself via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first, separate the entries with commas and put each ID in quotation marks.
