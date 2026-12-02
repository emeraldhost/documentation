---
slug: "tp-befehl-verwenden"
language: "de"
title: "So nutzt Du den Teleport-Befehl auf Deinem Minecraft Java Edition Server"
description: "Spieler auf Deinem Minecraft Java Edition Server per Teleport-Befehl im Chat oder in der Konsole teleportieren"
tags: []
date: "2025-06-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Tp-Befehl verwenden"
sort: 20
related: ["gameserver/minecraft/kick-ban-players", "gameserver/minecraft/upload-world", "gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-bluemap"]
---

Mit dem Befehl `tp` teleportierst Du Dich oder andere Spieler zu einem Spieler oder zu Koordinaten. Du kannst ihn im Ingame-Chat oder in der **Konsole** Deines Servers eingeben.

## Teleport-Befehle im Ingame-Chat nutzen

> [!WARNING]
> Stelle sicher, dass Du die notwendigen Rechte besitzt, um den Befehl auszuführen. Wie Du Dir OP-Rechte gibst, erfährst Du in der Anleitung [OP-Rechte vergeben](/tutorials/gameserver/minecraft/grant-op-rights).

1. **Server beitreten**\
   Logge Dich auf Deinen Minecraft-Server ein.

2. **Chat öffnen**\
   Öffne den Chat. Standardmäßig mit der Taste `t`.

3. **Befehl eingeben**\
   Nutze einen der folgenden Teleport-Befehle im Chat:

   ```text
   /tp <spielername>     # Teleportiert Dich zu einem Spieler
   /tp <spielername> <zielspielername>    # Teleportiert einen Spieler zu einem anderen Spieler
   /tp <X> <Y> <Z>     # Teleportiert Dich zu einer Koordinate
   /tp <spielername> <X> <Y> <Z>     # Teleportiert einen Spieler zu einer Koordinate
   ```

## Teleport-Befehle in der Server-Konsole nutzen

> [!NOTE]
> In der Konsole gibst Du Befehle ohne `/` ein, z.B. `tp Luca 100 64 200`.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Minecraft Java Edition Servers.

2. **Konsole aufrufen**\
   Klicke in der linken Seitenleiste auf **Konsole**. Dort findest Du die Box **Live Konsole**. Dieselbe Box siehst Du auch in der **Übersicht** Deines Servers.

3. **Befehl eingeben**\
   Verwende einen der folgenden Teleport-Befehle in der Konsole:

   ```text
   tp <spielername> <zielspielername>    # Teleportiert einen Spieler zu einem anderen Spieler
   tp <spielername> <X> <Y> <Z>     # Teleportiert einen Spieler zu einer Koordinate
   ```

   ![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl tp Luca 100 64 200 ist markiert](images/01-konsole-tp.webp)

> [!TIP]
> Einen Spieler zurück zu seinem Spawnpunkt schickst Du auch ohne Befehl: Auf der Spieler-Detailseite klickst Du im Bereich **Spawnpunkt** auf **Zum Spawnpunkt teleportieren**. Das klappt, solange Dein Server läuft, der Spieler gerade auf dem Server spielt und Du das Recht hast, Spieler zu verwalten. Steht als Spawnpunkt **Weltspawn** da, nennt die Spielerdatei keinen eigenen Spawnpunkt und der Button bleibt gesperrt. Wie Du die Detailseite öffnest, erfährst Du in der Anleitung [Spieler verwalten](/tutorials/gameserver/minecraft/manage-players).
