---
slug: "set-license-key"
language: "en"
title: "How to Set the License Key on Your FiveM Server"
description: "Set the FiveM license key on a FiveM server"
tags: []
date: "2026-04-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["fivem"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set License Key"
sort: 1
related: ["gameserver/fivem/join-server", "gameserver/fivem/kick-ban-players", "gameserver/fivem/set-port", "gameserver/fivem/set-steam-web-api-key"]
---

To start your FiveM server correctly, you need to set a license key from Cfx.re in the **License key** field of the **Config Editor**. Without a valid key, your server will not start.

## Generate license key

1. **Open Cfx.re Portal**\
   Open the official [Cfx.re Portal](https://portal.cfx.re/).

2. **Sign in**\
   Sign in with your Cfx.re account or create a new one.

3. **Generate key**\
   Create a new license key for your server and copy it.

   > [!NOTE]
   > When generating the key, you will be asked for the **IP address** of your server. You can find this in the dashboard of your server.

## Set license key

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter license key**\
   Enter the generated key in the **License key** field.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> If **txAdmin** is switched on, the **License key** field writes the key as `sv_licenseKey` into the `server.cfg` of your txAdmin profile. The field then only appears once you have finished the setup in txAdmin, see [Enable txAdmin](/tutorials/gameserver/fivem/enable-txadmin).

> [!WARNING]
> Never share your license key with other people. Each server requires its own unique key.
