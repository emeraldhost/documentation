---
slug: "enable-voice-chat"
language: "en"
title: "How to Enable Voice Chat on Your Enshrouded Server"
description: "Enable voice chat on an Enshrouded server"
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
short_title: "Enable Voice Chat"
sort: 9
related: ["gameserver/enshrouded/download-savegame", "gameserver/enshrouded/enable-text-chat", "gameserver/enshrouded/join-server", "gameserver/enshrouded/kick-ban-players"]
---

Enshrouded comes with its own voice chat. On your server it is **off** after the installation. You turn it on in the dashboard in the **Config Editor**, where you also decide whether players only hear each other nearby or server-wide.

## Enable voice chat

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn on voice chat**\
   In the **General** category, turn on the **Voice chat** switch. The **Voice chat mode** field then appears, where you choose the desired mode.

4. **Save**\
   Save the settings. Enshrouded rewrites `enshrouded_server.json` itself when it shuts down, so the Config Editor stops a running server to save. After the next start, voice chat is active.

## Voice chat modes

| **Voice chat mode** option | Value in the file | Description |
|-------|-------|-------------|
| **Proximity** | `Proximity` | Only players near you can hear you (default) |
| **Global** | `Global` | All players on the server can hear you |

The settings are stored as `enableVoiceChat` and `voiceChatMode` at the top level of the `enshrouded_server.json` file. The dashboard only rewrites `name`, `slotCount`, `queryPort` and `gameSettingsPreset` on every start. Your voice chat settings therefore stay in place permanently.

> [!WARNING]
> If you prefer to edit `enshrouded_server.json` via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first. A running server overwrites your changes when it shuts down. Afterwards, check the file with a JSON formatter like [JSONLint](https://jsonlint.com/) – a single missing comma can cause the server to discard your settings.

## In game

Once voice chat is active, players can mute their microphone, switch between push-to-talk and an open microphone and adjust the microphone input volume. On the **Social** page in the menu they can also lower the volume of individual players or mute them.

While you are in the **Config Editor**, you can also [Change Server Password](/tutorials/gameserver/enshrouded/change-server-password) or [Enable Text Chat](/tutorials/gameserver/enshrouded/enable-text-chat) at the same time.
