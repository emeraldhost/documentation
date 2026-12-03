---
slug: "enable-remote-api"
language: "en"
title: "How to Enable the Remote API on Your Space Engineers Server"
description: "Enable the Remote API on a Space Engineers server"
tags: []
date: "2026-07-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-engineers"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable Remote API"
sort: 11
related: ["gameserver/space-engineers/enable-experimental-mode", "gameserver/space-engineers/enable-ingame-scripts", "gameserver/space-engineers/join-server", "gameserver/space-engineers/kick-ban-players"]
---

The Remote API (VRage Remote API) allows your server to be managed remotely through an interface – for example to query the server status or control the server via external tools.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enable the Remote API**\
   Switch to **Expert mode** in the Config Editor. In the **Server** section, turn the **Remote API** switch on to enable it, or off to disable it.

4. **Restart the server**\
   Save the setting and restart your server for the change to take effect.

> [!NOTE]
> EmeraldHost sets the port for the Remote API for your server. You can see it in expert mode in the **Remote API port** field, but you cannot change it.
>
> The key that external tools need for access is in the `/config/SpaceEngineers-Dedicated.cfg` file in the `<RemoteSecurityKey>` entry. Your server gets its own random key during setup.
