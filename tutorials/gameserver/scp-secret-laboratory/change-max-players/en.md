---
slug: "change-max-players"
language: "en"
title: "How to Change the Maximum Number of Players on Your SCP: Secret Laboratory Server"
description: "Change the maximum number of players on a SCP: Secret Laboratory server"
tags: []
date: "2026-10-02"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["scp-secret-laboratory"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Max Players"
sort: 19
related: ["gameserver/scp-secret-laboratory/set-up-reserved-slots", "gameserver/scp-secret-laboratory/edit-config-files", "gameserver/scp-secret-laboratory/change-server-name", "gameserver/scp-secret-laboratory/adjust-round-flow"]
---

You set how many players can play on your server at the same time in the dashboard in the **Config Editor** in the **Maximum players** field. The field writes the `max_players` option to the `config_gameplay.txt` file. Values from `1` to `100` are allowed, the default value is `20`.

## Limits for the player count

Before you change the value, keep these limits in mind:

- **Verified servers at most 60**: Under normal circumstances, verified servers may have at most 60 slots – servers with more than 60 slots are removed from the server list. Learn more in the [Get your server verified](/tutorials/gameserver/scp-secret-laboratory/get-server-verified) guide.
- **Reserved slots**: Players with a reserved slot can still join a full server – the player count can then be above `max_players`. Learn more in the [Interaction with reserved slots](#interaction-with-reserved-slots) section.

## Change the player count

1. **Open the Config Editor**\
   Open the dashboard of your server and navigate to the **Config Editor**.

2. **Adjust the player count**\
   In the **General** section, enter the desired number of players in the **Maximum players** field.

   > [!NOTE]
   > **Example**\
   > For a server with 32 slots, enter `32`.

3. **Save and restart**\
   Click **Review and save** and choose **Restart**. The new player count only applies after the start.

## Interaction with reserved slots

If `use_reserved_slots` is set to `true` in `config_gameplay.txt` (default), players listed in the `UserIDReservedSlots.txt` file can still join even when `max_players` players are already on the server. The player count can therefore be above `max_players`.

If `use_reserved_slots` is set to `false`, no reserved slots apply – `max_players` is then the limit for everyone. You change `use_reserved_slots` directly in `config_gameplay.txt` via SFTP. You can learn how to fill the list in the [Set up reserved slots](/tutorials/gameserver/scp-secret-laboratory/set-up-reserved-slots) guide.

## Minimum player count for the round start

> [!NOTE]
> A round only starts once at least 2 players are on the server.
