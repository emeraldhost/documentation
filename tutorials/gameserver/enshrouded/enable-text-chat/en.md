---
slug: "enable-text-chat"
language: "en"
title: "How to Enable Text Chat on Your Enshrouded Server"
description: "Enable text chat on an Enshrouded server"
tags: []
date: "2026-08-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable Text Chat"
sort: 8
related: ["gameserver/enshrouded/create-backup", "gameserver/enshrouded/download-savegame", "gameserver/enshrouded/enable-voice-chat", "gameserver/enshrouded/join-server"]
---

Enshrouded comes with its own text chat. On your server it is **off** after the installation. You turn it on in the dashboard in the **Config Editor**.

## Enable text chat

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn on text chat**\
   In the **General** category, turn on the **Text chat** switch.

4. **Save**\
   Save the setting. Enshrouded rewrites `enshrouded_server.json` itself when it shuts down, so the Config Editor stops a running server to save. After the next start, text chat is active.

## Possible values

| **Text chat** switch | Value in the file | Description |
|-------|-------|-------------|
| on | `true` | Text chat is active |
| off | `false` | Text chat is completely disabled (default) |

The switch writes the `enableTextChat` key at the top level of the `enshrouded_server.json` file. The dashboard only rewrites `name`, `slotCount`, `queryPort` and `gameSettingsPreset` on every start. Your text chat setting therefore stays in place permanently.

> [!WARNING]
> If you prefer to edit `enshrouded_server.json` via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first. A running server overwrites your changes when it shuts down. Afterwards, check the file with a JSON formatter like [JSONLint](https://jsonlint.com/) – a single missing comma can cause the server to discard your settings.

## In game

Once text chat is active, you will find the chat log on the **Social** page in the menu. Players can select individual players there and mute their messages.

Voice chat is turned on with its own settings. You can read how that works under [Enable Voice Chat](/tutorials/gameserver/enshrouded/enable-voice-chat).
