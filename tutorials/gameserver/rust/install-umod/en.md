---
slug: "install-umod"
language: "en"
title: "How to Install uMod on Your Rust Server"
description: "Install uMod (formerly Oxide) on a Rust server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Install uMod"
sort: 9
related: ["gameserver/rust/change-world-size", "gameserver/rust/create-backup", "gameserver/rust/join-server", "gameserver/rust/set-custom-map-url"]
---

uMod (formerly Oxide) is the most widely used modding framework for Rust and provides access to thousands of plugins. On EmeraldHost you can enable uMod directly via the dashboard. Your server then downloads uMod on every start and keeps it up to date.

> [!WARNING]
> uMod only runs on the normal version of Rust, not on a Steam beta branch such as `staging`. If a beta branch is entered, your server starts without uMod and points this out in the console. If you need plugins on a beta branch, choose **Carbon** as the **Mod framework** instead.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enable uMod**\
   In the **General** section, select **uMod (Oxide)** in the **Mod framework** field.

   > [!NOTE]
   > If the **Mod framework** is set to **Follow the uMod switch**, the **uMod (Oxide)** switch decides whether uMod is loaded. In that case you can also simply turn on this switch.

4. **Check the branch**\
   Switch to **Expert mode** and check in the **Server and performance** section that the **Steam beta branch** field is empty. Then save the settings.

5. **Restart the server**\
   Restart your server. uMod is installed and loaded automatically on start.

## Adding plugins

After installing uMod, you can place plugins in the `/oxide/plugins/` folder. uMod automatically detects new `.cs` files and hot-reloads them while the server is running.

You can find plugins here, among others:

- [uMod plugin list](https://umod.org/plugins)

> [!TIP]
> After every Rust update, check whether your plugins are still compatible. Many plugins need to be updated after major game updates. Create a [backup](/tutorials/gameserver/rust/create-backup) before major changes.
