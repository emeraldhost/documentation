---
slug: "pause-world-when-empty"
language: "en"
title: "How to Set Whether the World of Your Stormforge Server Pauses Without Players"
description: "Use the Config Editor to set whether the world of your Stormforge server pauses or keeps running without players."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Pause World When Empty"
sort: 10
related: ["gameserver/stormforge/change-world-settings", "gameserver/stormforge/change-world-seed", "gameserver/stormforge/control-automatic-updates"]
---

As shipped, the world of your Stormforge server pauses while nobody is online. The server itself keeps running. You control this in the dashboard in the **Config Editor** with the **Pause when nobody is online** switch.

| Switch | Effect |
| --- | --- |
| On (default) | The world pauses while nobody is online. |
| Off | The world keeps running even when nobody is online. |

## Change pauseWhenEmpty

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Flip the switch**\
   In the **General** section, turn the **Pause when nobody is online** switch on or off.

4. **Save and restart**\
   Click **Review and save** and choose **Restart**.

> [!NOTE]
> The switch writes the `pauseWhenEmpty` key at the top level of the `settings.json` file in your server's main directory. If you edit the file by hand instead, only do so while the server is stopped, because the running server rewrites it itself. The file must stay valid JSON. What happens with a faulty `settings.json` is described in [Change World Settings](/tutorials/gameserver/stormforge/change-world-settings).
