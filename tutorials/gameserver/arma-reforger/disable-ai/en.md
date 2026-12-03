---
slug: "disable-ai"
language: "en"
title: "How to Disable or Limit AI on Your Arma Reforger Server"
description: "Completely disable AI on an Arma Reforger server or limit the number of AI units"
tags: []
date: "2026-10-02"
visibility: "public"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Disable AI"
sort: 19
related: ["gameserver/arma-reforger/improve-performance", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/change-scenario-settings", "gameserver/arma-reforger/set-up-game-master"]
---
In the dashboard, you can use the **Config Editor** to turn off AI on your server completely or set an upper limit for the number of AI units. This is useful e.g. for pure PvP servers or to save server performance.

> [!NOTE]
> The **AI off** and **AI limit** fields write the `disableAI` and `aiLimit` entries in the `"operating"` section of the `config.json`. This section is already in the file after the installation. The dashboard does not overwrite it when the server starts, so your settings are kept.

## Available options

| Field in the Config Editor | Entry in the config.json | After the installation | Description |
|----------------------------|--------------------------|------------------------|-------------|
| **AI off** | `disableAI` | off (`false`) | When on, AI is disabled completely on the server. |
| **AI limit** | `aiLimit` | `-1` | Maximum number of AI units (`-1` to `10000`). Once the limit is reached, no system can spawn more AI. `-1` means no limit. |

You find both fields in the **Config Editor** in the **Operation and performance** area.

## Disable AI completely

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn off AI**\
   In the **Operation and performance** area, turn on the **AI off** switch.

4. **Restart the server**\
   Save the setting and restart your server.

> [!WARNING]
> The **AI off** switch turns off AI functionality on the server completely. Scenarios that include AI enemies or AI squads (e.g. Combat Ops or Conflict with AI squads) will then no longer work as intended. Only choose complete deactivation if your scenario works without AI.

## Limit the number of AI units

Instead of turning off AI completely, you can also set an upper limit. This helps especially with performance problems caused by too many AI units. The limit applies to all systems that spawn AI – including e.g. AI placed by a [Game Master](/tutorials/gameserver/arma-reforger/set-up-game-master).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the AI limit**\
   In the **Operation and performance** area, enter the desired maximum in the **AI limit** field, e.g. `60`.

   If the **AI off** switch is on, turn it off – otherwise AI stays disabled completely and the limit has no effect.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> To remove the limit again, enter `-1` in the **AI limit** field. You set player limits per faction via the `missionHeader` section – see [Change Scenario Settings](/tutorials/gameserver/arma-reforger/change-scenario-settings).

> [!TIP]
> You can find more tips for better server performance in the guide [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance). You get an overview of all settings under [Configure Server](/tutorials/gameserver/arma-reforger/configure-server).
