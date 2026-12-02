---
slug: "wetter-veraendern"
language: "de"
title: "Wetter in Minecraft Java Edition verändern"
description: "Schritt-für-Schritt-Anleitung, wie Du das Wetter in Minecraft Java Edition per Ingame-Chat oder Konsole änderst"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Wetter verändern"
sort: 26
related: ["gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/moderate-server"]
---

> [!WARNING]
> Stelle sicher, dass Du die notwendigen Rechte besitzt, um den Befehl auszuführen! Hier findest Du eine Anleitung, wie Du Dir OP-Rechte gibst: [Anleitung](/tutorials/gameserver/minecraft/grant-op-rights)

## Wetter-Befehle

| Befehl | Wirkung |
| --- | --- |
| `weather clear` | klares Wetter |
| `weather rain` | Regen |
| `weather thunder` | Gewitter |

## Wetter über den Ingame-Chat ändern

1. **Chat öffnen**\
   Öffne den Chat. Standardmäßig mit der Taste `t`.

2. **Befehl eingeben**\
   Gib einen der Wetter-Befehle mit `/` davor ein, z.B.:

   ```text
   /weather clear
   ```

## Wetter über die Server-Konsole ändern

> [!WARNING]
> In der Konsole müssen alle Befehle ohne `/` eingegeben werden! Daran erinnert Dich auch das Slash-Symbol vor dem Eingabefeld der Konsole.

> [!NOTE]
> Für die Konsole brauchst Du in Deinem Team das Recht **Konsole: Befehle senden**. Ohne dieses Recht zeigt die Box **Live Konsole** den Hinweis „Kein Zugriff auf die Konsole“.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Minecraft Java Edition Servers.

2. **Konsole öffnen**\
   Klicke in der linken Seitenleiste auf **Konsole** oder nutze die Box **Live Konsole** in der **Übersicht** Deines Servers. Mehr dazu unter [Konsole nutzen](/tutorials/gameserver/use-console).

3. **Befehl eingeben**\
   Gib einen der Wetter-Befehle ohne `/` ein, z.B.:

   ```text
   weather clear
   ```

   ![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl weather clear ist markiert](images/01-konsole-weather.webp)
