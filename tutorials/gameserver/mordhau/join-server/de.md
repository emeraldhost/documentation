---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Mordhau Server bei"
description: "Einem Mordhau Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["mordhau"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 4
related: ["gameserver/mordhau/add-admin", "gameserver/mordhau/add-mods", "gameserver/mordhau/create-backup", "gameserver/mordhau/kick-ban-players"]
---

Deinen Server findest Du entweder über den Serverbrowser im Spiel, oder Du verbindest Dich über Steam direkt mit der Adresse Deines Servers.

## Verbindungsdaten finden

> [!IMPORTANT]
> Die IP-Adresse und die Ports Deines Servers findest Du in der **Verwaltung**. Für die Verbindung über Steam verwendest Du den **Query Port**, nicht den Game Port. Das ist der häufigste Grund, warum ein Beitritt scheitert.

## Über den Serverbrowser im Spiel

1. **Mordhau starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Serverbrowser öffnen**\
   Wähle im Hauptmenü **Fight**. Du landest im Serverbrowser mit der Liste aller öffentlichen Server.

3. **Server suchen**\
   Gib im Suchfeld den Namen Deines Servers ein. So findest Du ihn deutlich schneller als durch Scrollen in der vollen Liste.

4. **Beitreten**\
   Wähle Deinen Server aus der Liste aus und tritt ihm bei.

> [!NOTE]
> **Passwortgeschützter Server**\
> Ist für Deinen Server ein Passwort gesetzt, wirst Du beim Beitreten danach gefragt. Das Passwort findest Du in der Verwaltung Deines Servers im **Config-Editor** im Feld **Server-Passwort**.

## Über Steam verbinden

Wenn Du gezielt über die Adresse Deines Servers beitreten möchtest, nutzt Du einen Steam-Verbindungslink.

1. **Steam starten**\
   Stelle sicher, dass Steam auf Deinem PC läuft und Du angemeldet bist.

2. **Verbindungslink zusammenbauen**\
   Setze den Link aus der IP-Adresse und dem **Query Port** Deines Servers zusammen:

   ```text
   steam://connect/<IP-Adresse>:<Query Port>
   ```

   > [!WARNING]
   > Hier gehört der **Query Port** hinein, nicht der Game Port. Beide Werte stehen in der **Verwaltung** Deines Servers.

3. **Link öffnen**\
   Gib den Link in die Adresszeile Deines Browsers ein oder öffne ihn unter Windows mit `Win` + `R`. Steam startet Mordhau und verbindet Dich mit Deinem Server.

> [!TIP]
> Speichere Dir den fertigen Link als Lesezeichen oder gib ihn an Deine Mitspieler weiter – so muss niemand den Server im Browser suchen.

## Welche Ports nutzt Mordhau?

> [!NOTE]
> Ein Mordhau Server belegt drei Ports:
>
> | Port | Protokoll | Verwendung |
> |------|-----------|------------|
> | Game Port | UDP | Überträgt die eigentlichen Spieldaten |
> | Query Port | UDP | Serverabfrage: Hierüber erscheint Dein Server in der Serverliste, und hierüber läuft die Verbindung per Steam-Link |
> | Beacon Port | UDP | Wird beim Verbindungsaufbau der Spieler genutzt |
>
> Welche Werte für Deinen Server gelten, siehst Du in der **Verwaltung**. Alle drei Ports müssen erreichbar sein – fehlt einer, kann der Beitritt scheitern, obwohl der Server läuft.

## Server erscheint nicht im Serverbrowser

Im Serverbrowser im Spiel erscheint Dein Server auch ohne weitere Einstellung. Soll er zusätzlich in der Steam-Serverliste erscheinen, schaltest Du das im **Config-Editor** ein. Der Schalter setzt den Eintrag `bAdvertiseServerViaSteam` in der `Game.ini`.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schalter einschalten**\
   Schalte **In der Steam-Serverliste** ein. Der Config-Editor setzt damit `bAdvertiseServerViaSteam=True`.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> Frisch gestartete Server brauchen einige Minuten, bis sie in der Serverliste auftauchen. Über den Steam-Verbindungslink kommst Du auch dann schon auf Deinen Server, wenn er noch nicht gelistet ist.

> [!NOTE]
> Die `Game.ini` wird bereits bei der Installation Deines Servers angelegt, zunächst nur mit wenigen Einträgen. Die übrigen Einträge schreibt Mordhau hinein, wenn Dein Server einmal gestartet und wieder gestoppt wurde. Fehlt ein Eintrag, den Du ändern möchtest, starte Deinen Server einmal und stoppe ihn wieder.
