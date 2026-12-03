---
slug: "change-game-mode"
language: "en"
title: "How to Change the Game Mode on Your Counter-Strike 2 Server"
description: "Change game mode on a Counter-Strike 2 server"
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
short_title: "Change Game Mode"
sort: 3
related: ["gameserver/counter-strike-2/add-mods", "gameserver/counter-strike-2/add-workshop-maps", "gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/configure-server"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select game mode**\
   In the **General** section, select the desired game mode in the **Game mode** field.

4. **Restart the server**\
   Save the setting and restart your server.

## Available game modes

| Game mode in the Config Editor | Value | Description |
|--------------------------------|-------|-------------|
| **Competitive** | `competitive` | Classic 5v5 ranked match (default) |
| **Wingman** | `wingman` | 2v2 on smaller maps |
| **Casual** | `casual` | Relaxed gameplay with larger teams |
| **Deathmatch** | `deathmatch` | Free deathmatch without rounds |
| **Custom** | `custom` | Custom game mode |

> [!NOTE]
> The round, team and bot rules in the **Config Editor** apply to the game mode that is set. If you switch the mode, check these fields again afterwards, see [Configure Server](/tutorials/gameserver/counter-strike-2/configure-server).

> [!TIP]
> You can change the map your server starts on via the **Start map** field in the **Config Editor**.
