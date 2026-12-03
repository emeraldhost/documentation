---
slug: "change-map"
language: "en"
title: "How to Change the Map on Your Counter-Strike 2 Server"
description: "Change map on a Counter-Strike 2 server"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Map"
sort: 4
related: ["gameserver/counter-strike-2/add-workshop-maps", "gameserver/counter-strike-2/change-game-mode", "gameserver/counter-strike-2/configure-server", "gameserver/counter-strike-2/create-backup"]
---

## Change map via dashboard

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select map**\
   In the **General** section, select the desired map in the **Start map** field. The default is **Dust II**.

4. **Restart the server**\
   Save the setting and restart your server.

> [!TIP]
> Alternatively, you pick the start map in the dashboard on the **Worlds** page: click the menu (**…**) in the row of the desired map and select **Set as standard** or **Switch now**. Learn more in [Manage Worlds and Saves](/tutorials/gameserver/manage-worlds).

## Available maps

| Map | Type |
|-----|------|
| `de_dust2` | Defusal |
| `de_mirage` | Defusal |
| `de_inferno` | Defusal |
| `de_nuke` | Defusal |
| `de_overpass` | Defusal |
| `de_ancient` | Defusal |
| `de_ancient_night` | Defusal |
| `de_anubis` | Defusal |
| `de_vertigo` | Defusal |
| `de_train` | Defusal |
| `de_cache` | Defusal |
| `de_boulder` | Defusal |
| `de_debris` | Defusal |
| `de_eldorado` | Defusal |
| `de_fachwerk` | Defusal |
| `de_poseidon` | Defusal |
| `cs_italy` | Hostage |
| `cs_office` | Hostage |
| `cs_shelter` | Hostage |
| `ar_baggage` | Arms Race |
| `ar_pool_day` | Arms Race |
| `ar_shoots` | Arms Race |
| `ar_shoots_night` | Arms Race |

You cannot select workshop maps as the start map. How to load them is described in [Add Workshop Maps](/tutorials/gameserver/counter-strike-2/add-workshop-maps).

## Change map via console

You can also change the map live via the **server console** in the dashboard:

```text
changelevel de_dust2
```
