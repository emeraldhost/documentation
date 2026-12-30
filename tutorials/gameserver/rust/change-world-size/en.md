---
slug: "change-world-size"
language: "en"
title: "How to Change the World Size of Your Rust Server"
description: "Change world size on a Rust server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-30"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Size"
sort: 7
related: ["gameserver/rust/change-server-description", "gameserver/rust/change-server-name", "gameserver/rust/create-backup", "gameserver/rust/install-umod"]
---

The world size determines how large the generated world on your server is.

> [!NOTE]
> Values from 1000 (small) to 6000 (large) are allowed, default: 3000. Larger maps need more RAM and time to load. If you have entered a **Custom map (URL)**, the world size is not used.

> [!WARNING]
> After the next restart, Rust loads a different map without the previous buildings and boxes. So only change this value together with a wipe and create a backup first, see [Wipe the server](/tutorials/gameserver/rust/wipe-server).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change world size**\
   In the **World and map** section, enter the desired value in the **World size** field and save the setting.

4. **Restart the server**\
   Restart your server for the change to take effect.
