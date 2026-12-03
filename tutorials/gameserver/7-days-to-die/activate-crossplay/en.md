---
slug: "activate-crossplay"
language: "en"
title: "How to Enable Crossplay on Your 7 Days to Die Server"
description: "Enable crossplay for Xbox and PlayStation on a 7 Days to Die server"
tags: []
date: "2025-09-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["7-days-to-die"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Activate Crossplay"
sort: 1
related: ["gameserver/7-days-to-die/add-admin", "gameserver/7-days-to-die/add-mods", "gameserver/7-days-to-die/add-savegame", "gameserver/7-days-to-die/change-map"]
---

You can enable crossplay so that Xbox and PlayStation players can join your server.

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Change settings**\
   Set the following values:

   | Setting | Category | Value |
   |---------|----------|-------|
   | **Maximum players** | **General** | at most `8` |
   | **Crossplay** | **Server and performance** | on |
   | **Easy Anti-Cheat** | **Server and performance** | on |
   | **Ignore EOS sanctions** (Expert mode) | **Server and performance** | off |

   You only see **Ignore EOS sanctions** once you switch to **Expert mode** at the top. It is off out of the box.

3. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**.

> [!NOTE]
> Crossplay is limited to a maximum of 8 players.

> [!WARNING]
> Do not change these values directly in `serverconfig.xml`. The dashboard passes `ServerMaxPlayerCount`, `ServerAllowCrossplay`, `EACEnabled` and `IgnoreEOSSanctions` from the **Config Editor** on every start, so the values in the file have no effect.
