---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Left 4 Dead 2 Server bei"
description: "Einem Left 4 Dead 2 Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["left-4-dead-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 4
related: ["gameserver/left-4-dead-2/add-admin", "gameserver/left-4-dead-2/add-mods", "gameserver/left-4-dead-2/create-backup", "gameserver/left-4-dead-2/kick-ban-players"]
---

Left 4 Dead 2 ist auf Lobbys ausgelegt. Auf einen eigenen Server kommst Du am zuverlässigsten über die **Direktverbindung** mit der Spielkonsole oder über die **Steam-Favoriten**.

> [!IMPORTANT]
> Damit Spieler direkt beitreten können, muss im **Config-Editor** der Schalter **Nur über die Lobby beitreten** ausgeschaltet sein (in der `server.cfg`: `sv_allow_lobby_connect_only 0`). So ist Dein Server nach der Installation bereits eingestellt. Ist der Schalter eingeschaltet, ist der Beitritt ausschließlich über eine Matchmaking-Lobby möglich und jede Direktverbindung schlägt fehl. Wie Du das prüfst, steht weiter unten.

## Verbindungsdaten finden

> [!NOTE]
> Die **IP-Adresse** und den **Game Port** Deines Servers findest Du in der **Verwaltung** Deines Servers. Left 4 Dead 2 nutzt für den Spielbetrieb und für Serverabfragen denselben Port – es gibt **keinen separaten Query Port**.

> [!WARNING]
> Trage immer den **Game Port** aus der Verwaltung ein. Der Port `27005` ist der lokale Client-Port Deines Spiels und darf nicht als Serveradresse verwendet werden.

## Direktverbindung auf dem Server erlauben

Bei der Installation wird die `server.cfg` mit der Zeile `sv_allow_lobby_connect_only 0` angelegt, Direktverbindungen sind also von Anfang an erlaubt. Hast Du die Einstellung geändert, stellst Du sie so zurück:

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Direktverbindung freigeben**\
   Schalte im Bereich **Spieler und Lobby** den Schalter **Nur über die Lobby beitreten** aus.

   > [!NOTE]
   > Der Schalter steuert den Wert `sv_allow_lobby_connect_only` in der `server.cfg`. Die Engine beschreibt ihn so: Steht er auf `1`, dürfen Spieler dem Server nur aus einer Matchmaking-Lobby heraus beitreten und sich nicht direkt verbinden.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## Entwicklerkonsole im Spiel aktivieren

Die Konsole ist in Left 4 Dead 2 standardmäßig deaktiviert.

1. **Left 4 Dead 2 starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Einstellungen öffnen**\
   Öffne die **Optionen** und wechsle zu **Tastatur/Maus**.

3. **Konsole aktivieren**\
   Aktiviere dort die **Entwicklerkonsole**.

## Über die Spielkonsole verbinden

1. **Konsole öffnen**\
   Drücke im Spiel `~`, um die Konsole zu öffnen.

2. **Verbinden**\
   Gib folgenden Befehl ein:

   ```text
   connect IP:Port
   ```

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > connect 169.254.169.254:27015
   > ```
   >
   > Setze hier die IP-Adresse und den Game Port aus Deiner Verwaltung ein.

## Über die Steam-Favoriten

1. **Steam öffnen**\
   Öffne den Steam-Client.

2. **Server-Browser öffnen**\
   Klicke oben links auf **Anzeige** und wähle **Spielserver**.

3. **Server hinzufügen**\
   Klicke auf den Tab **Favoriten** und dann unten rechts auf **+**.

4. **Serveradresse eintragen**\
   Gib die IP-Adresse und den Game Port Deines Servers ein und bestätige.

5. **Beitreten**\
   Wähle den Server aus und verbinde Dich. Der Server erscheint anschließend auch im Spiel im Favoriten-Bereich.

> [!NOTE]
> **Server erscheint nicht in der öffentlichen Serverliste?**\
> Die Direktverbindung über IP und Port und die Steam-Favoriten funktionieren auch dann. Damit Deine Freunde den Server leichter finden, kannst Du im **Config-Editor** im Bereich **Spieler und Lobby** im Feld **Steam-Gruppe (ID)** die ID Deiner Steam-Gruppe eintragen. Mitglieder sehen den Server dann bei den Gruppenservern.
