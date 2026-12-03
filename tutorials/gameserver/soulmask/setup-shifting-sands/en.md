---
slug: "setup-shifting-sands"
language: "en"
title: "How to Set Up Shifting Sands on Your Soulmask Server"
description: "Set up Shifting Sands DLC on a Soulmask server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Setup Shifting Sands"
sort: 16
related: ["gameserver/soulmask/kick-ban-players", "gameserver/soulmask/set-admin-password", "gameserver/soulmask/set-server-password", "gameserver/soulmask/change-save-interval"]
---

Shifting Sands is the desert map from the DLC of the same name. On your server you set it as the map in the **Config Editor**.

> [!WARNING]
> For the Shifting Sands map all players need the **Shifting Sands DLC**.

## Select Shifting Sands as the map

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select map**\
   In the **World and saving** section, select the **Shifting Sands** map in the **Map** field.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> When you switch to Shifting Sands for the first time, the server starts a new world. The Cloud Mist Forest world is kept and loaded again when you switch the **Map** field back to **Cloud Mist Forest**. More on this in [Change map](/tutorials/gameserver/soulmask/change-map).

## Cross-map cluster of two servers

In a cross-map cluster, Cloud Mist Forest and Shifting Sands run at the same time on two servers, and players travel between both maps. This requires additional startup parameters for the server ID and the address of the main server.

> [!IMPORTANT]
> You currently cannot set these startup parameters yourself in the dashboard, the **Config Editor** has no fields for them. You therefore cannot set up a cross-map cluster yourself at the moment. Every Soulmask server runs exactly one map, which you select in the **Map** field.
