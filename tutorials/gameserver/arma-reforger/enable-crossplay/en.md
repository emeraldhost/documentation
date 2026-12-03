---
slug: "enable-crossplay"
language: "en"
title: "How to Use Crossplay on Your Arma Reforger Server"
description: "Use crossplay on an Arma Reforger server so players on PC, Xbox and PlayStation 5 can play together"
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
short_title: "Use Crossplay"
sort: 14
related: ["gameserver/arma-reforger/join-server", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/troubleshoot-server"]
---
With crossplay, players on PC, Xbox and PlayStation 5 can play together on your server. After the installation, crossplay is switched on on your server. You turn it on or off in the **Config Editor** with the **Crossplay** switch.

## Turn crossplay on or off

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set crossplay**\
   Turn on the **Crossplay** switch so that players on Xbox and PlayStation 5 can join as well. When it is off, only PC players can join.

4. **Restart the server**\
   Save the setting and restart your server.

| Platform | Crossplay on | Crossplay off |
|----------|--------------|---------------|
| PC | Yes | Yes |
| Xbox | Yes | No |
| PlayStation 5 | Yes | No |

> [!NOTE]
> The **Crossplay** switch writes the `crossPlatform` entry in the `game` section of `config.json`. The dashboard does not overwrite this entry on server start, so your setting is kept. You can find out which entries the dashboard overwrites on every start in [Configure Server](/tutorials/gameserver/arma-reforger/configure-server).

## What to watch out for with console players

If players on Xbox and PlayStation 5 should play on your server, keep these two points in mind.

### Mods for consoles

Not every mod is also available for Xbox and PlayStation 5. If a mod from the `"mods"` section of `config.json` is not available on a console, players on that console may not be able to join your server. After adding new mods, have a console player test joining.

You can learn how to add mods in the [Add Mods](/tutorials/gameserver/arma-reforger/add-mods) guide.

### Keep BattlEye switched on

For console players, keep BattlEye switched on. Without BattlEye, your server does not appear in the server browser on PlayStation 5. This is how you check the setting:

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Check BattlEye**\
   Make sure the **BattlEye** switch is turned on.

4. **Restart the server**\
   Save the setting and restart your server.

## How console players join your server

Console players find your server using the search in the server browser. For this, your server must be visible there.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Check visibility**\
   Make sure the **Listed in the server list** switch is turned on.

4. **Restart the server**\
   Save the setting and restart your server.

5. **Search for the server**\
   The players open the **Multiplayer** section in Arma Reforger and search for the name of your server there.

> [!NOTE]
> You can find a detailed guide on joining under [Join Server](/tutorials/gameserver/arma-reforger/join-server).
