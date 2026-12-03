---
slug: "enable-raids"
language: "en"
title: "How to Enable or Disable Raids on Your Palworld Server"
description: "Enable or disable raids on a Palworld server"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable Raids"
sort: 26
related: ["gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-pvp", "gameserver/palworld/add-mods", "gameserver/palworld/join-server"]
---

You can set whether enemy raids on player bases take place. In the dashboard, the setting is called **Base raids**. On your server it is **off** by default, so bases are left alone until you turn it on.

## Set raids in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, click the **Gameplay** category. There you find the **Base raids** setting. Alternatively, search for "raids" in the search field at the top.

3. **Turn raids on or off**\
   Turn on **Base raids** so that enemy groups attack player bases from time to time. When it is off, bases are left alone. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

| Setting | Description |
|---------|-------------|
| On | Raids enabled |
| Off | Raids disabled (default) |

> [!WARNING]
> Do not change the `bEnableInvaderEnemy` entry directly in `PalWorldSettings.ini`. The dashboard rewrites it with the value from the **Config Editor** on every server start, so a change in the file has no effect.
