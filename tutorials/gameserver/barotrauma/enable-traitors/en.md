---
slug: "enable-traitors"
language: "en"
title: "How to Enable Traitors on Your Barotrauma Server"
description: "Enable traitors on a Barotrauma server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["barotrauma"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable Traitors"
sort: 15
related: ["gameserver/barotrauma/join-server", "gameserver/barotrauma/enable-karma", "gameserver/barotrauma/kick-ban-players", "gameserver/barotrauma/set-server-password"]
---

You can enable the traitor system so that players may be secretly assigned as traitors during rounds.

1. **Join the server as admin**\
   Join your server and make sure you have admin rights.

2. **Open Game Mode Settings**\
   While in the server lobby, open the **Game Mode Settings** menu.

3. **Open Traitor Settings**\
   Navigate to the **Traitor Settings** section.

4. **Set Traitor Probability**\
   Set **Traitor Probability** to a value greater than **0**. A higher value means traitors appear more frequently.

5. **Set Max Danger Level**\
   Set the **Max Danger Level** to control how difficult traitor objectives can be.

6. **Set minimum players**\
   Set the minimum number of players required for a traitor to be assigned. This prevents traitors from appearing in very small crews.

7. **Start the round**\
   Apply the settings by starting a new round.

> [!NOTE]
> The traitor settings take effect from the next round onwards. The higher the traitor probability, the more likely a player becomes a traitor.

> [!TIP]
> Start with a low traitor probability and increase it over time to find the right balance for your group.

> [!NOTE]
> **Alternative in the Config Editor**\
> You can also set the traitor probability in the **Config Editor** of your dashboard. Switch to **Expert mode** and, in the **Gameplay and respawn** section, enter a value from `0` (never) to `1` (every round) in the **Traitor probability** field. After installation the value is `0`, so traitors are turned off.
