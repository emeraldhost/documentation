---
slug: "kick-ban-players"
language: "en"
title: "How to Kick and Ban Players on Your Minecraft Java Edition Server"
description: "Kick and ban players on a Minecraft Java Edition server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Kick & Ban Players"
sort: 18
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/use-tp-command"]
---

You can kick or ban players directly in the dashboard. Alternatively, as an operator you can do this by command in the in-game chat or in the server console (without `/`).

## Kick and ban players in the dashboard (recommended)

On the **Players** page of your server's dashboard you kick and ban players without commands. While your server is running, every change goes to the console as a command immediately. While it is off, we write it directly into the files and it applies from the next start.

1. **Open the players page**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Kick or ban a player**\
   In the player list, open the **…** menu at the end of the row and choose **Kick** or **Ban**. You also find both buttons at the top of the player's detail page. Kicking only works while your server is running and the player is online. When kicking, you can enter an optional **Reason** the player sees when disconnected, then confirm with **Kick**. The player can rejoin right away.

   ![Player list with the menu of Jonas open, the "Kick" and "Ban" entries are highlighted](images/01-spieler-menue.en.webp)

   !["Kick Jonas" dialog with the reason "Bitte neu verbinden" (1) and the "Kick" button (2)](images/02-kicken.en.webp)

3. **Set up the ban**\
   In the ban dialog you can optionally enter a **Reason** of up to 120 characters. Letters, numbers, spaces and `. , ! ? _ -` are allowed. The player sees the reason when trying to join. If the player is online, the ban disconnects them right away, no extra kick needed.

   If you ban from the player list on a computer, you also choose the **Duration**: **Permanent**, **1 day**, **7 days** or **Custom** with a **Number of days** from 1 to 365. The button then reads e.g. **Ban permanently** or **Ban for 7 days**. Minecraft itself has no timed bans, so we lift a timed ban automatically when it ends. On a phone and on the detail page there is no duration, the ban is permanent there.

4. **Ban the IP address too (optional)**\
   With the **Ban the IP address too** switch you also block the player's IP address. Other accounts from this network then cannot join either. On a computer, in the player list, this works for a player who is online right now while your server is running, or with the last IP address the console showed for them. On a phone and on the detail page the switch only appears while the player is online. The IP ban is permanent, even next to a timed ban.

   !["Ban Jonas" dialog with the reason "Griefing am Spawn" (1), the duration "7 days" (2) and the "Ban the IP address too" switch (3)](images/03-bannen.webp)

5. **Ban a player in advance (optional)**\
   You can also ban players who have never been on your server: click **Add player**, enter the **Minecraft name**, choose **Ban** under **Where to?** and, if needed, enter a reason of up to 120 characters in the **Reason** field. The player sees it when trying to join. Then click **Ban**. On a phone the field is **Name or UUID**, you choose **Banned** under **Which list** and tap **Add**. There is no reason field there.

   !["Add player" dialog with the Minecraft name Finn (1), "Ban" chosen under "Where to?" (2) and the "Reason" field (3)](images/04-vorab-bannen.en.webp)

Banned players can no longer join the server, not even via the allowlist. The **Banned** tab lists all banned players. You lift a ban with **Unban**, on a computer in the **…** menu at the end of the row. In the dialog that follows, confirm with **Lift ban**. If the player is not on the allowlist, the dialog offers the **Put back on the Allowlist** switch. If your allowlist is on, enable it, otherwise the player still cannot join. This does not lift an IP ban, use the `pardon-ip` command for that (see below). You can find more about the page under [Manage players](/tutorials/gameserver/minecraft/manage-players).

!["Lift the ban of Finn" dialog with the "Put back on the Allowlist" switch (1) and the "Lift ban" button (2)](images/05-bann-aufheben.en.webp)

## Kick and ban players by command

> [!NOTE]
> You need OP rights to use these commands. See [Grant OP rights](/tutorials/gameserver/minecraft/grant-op-rights).

### Kick a player

```text
/kick <name> [reason]
```

The player is removed from the server but can rejoin.

### Ban a player

```text
/ban <name> [reason]
```

The player is permanently banned from the server.

### Ban a player by IP

```text
/ban-ip <ip>
```

The specified IP address is permanently banned from the server.

### Unban a player

```text
/pardon <name>
```

The player's ban is lifted.

### Unban an IP

```text
/pardon-ip <ip>
```

The IP ban is lifted.

> [!TIP]
> In the server console, commands are entered without `/`, e.g. `kick playername`.

### All commands

| Command | Description |
|---------|-------------|
| `/kick <name> [reason]` | Kick a player |
| `/ban <name> [reason]` | Ban a player |
| `/ban-ip <ip>` | Ban an IP address |
| `/pardon <name>` | Unban a player |
| `/pardon-ip <ip>` | Unban an IP address |
