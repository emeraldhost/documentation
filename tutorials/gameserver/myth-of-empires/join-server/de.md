---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Myth of Empires Server bei"
description: "Einem Myth of Empires Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["myth-of-empires"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 5
related: ["gameserver/myth-of-empires/add-savegame", "gameserver/myth-of-empires/create-backup", "gameserver/myth-of-empires/download-savegame", "gameserver/myth-of-empires/kick-ban-players"]
---

Deinem Myth of Empires Server trittst Du über den Serverbrowser im Spiel bei. Dort suchst Du Deinen Server anhand seines **Namens** und verbindest Dich mit einem Klick.

> [!NOTE]
> Über Steam – also den Steam-Serverbrowser oder die Steam-Favoriten – lässt sich ein Myth of Empires Server **nicht** betreten. Der Weg auf Deinen Server führt über den Serverbrowser im Spiel, in dem Du Deinen Server anhand seines Namens suchst. Gib Deinem Server deshalb einen eindeutigen Namen, den Du in der Liste schnell wiederfindest.

## Server im Spiel suchen

1. **Myth of Empires starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Eigene Server öffnen**\
   Wähle im Hauptmenü **Custom Server** (Eigener Server).

3. **Reiter wählen**\
   Wechsle auf den Reiter **Single Server**. Dort werden einzelne Server aufgelistet.

   > [!NOTE]
   > Gehört Dein Server zu einem Verbund aus mehreren Karten, findest Du ihn stattdessen unter dem Reiter **World**.

4. **Server suchen**\
   Gib den Namen Deines Servers in das Suchfeld ein. Die Liste wird auf passende Treffer eingegrenzt.

   > [!TIP]
   > Den Namen Deines Servers findest Du in der **Verwaltung** im **Config-Editor** im Feld **Servername**. Suche notfalls nur nach einem markanten Teil des Namens.

5. **Verbinden**\
   Klicke Deinen Server an und bestätige den Beitritt.

6. **Passwort eingeben**\
   Hast Du für Deinen Server ein Passwort gesetzt, wirst Du beim Beitreten danach gefragt. Trage es ein und bestätige. Ein Passwort setzt Du im **Config-Editor** im Bereich **Server** im Feld **Weitere Spielparameter**, zum Beispiel mit `-PrivateServerPassword=DeinPasswort`.

7. **Charakter erstellen**\
   Beim ersten Beitritt legst Du Deinen Charakter an. Danach wird Dein Fortschritt auf dem Server gespeichert.

## Server erscheint nicht in der Liste

1. **Server prüfen**\
   Sieh in der **Verwaltung** nach, ob Dein Server tatsächlich läuft. Ein frisch gestarteter Server braucht einen Moment, bis er sich in der offiziellen Serverliste angemeldet hat.

2. **Liste aktualisieren**\
   Aktualisiere die Serverliste im Spiel und suche erneut.

3. **Namen prüfen**\
   Vergleiche die Schreibweise: Suchst Du nach einem Namen mit Tippfehler, bleibt die Liste leer. Suche im Zweifel nur nach einem kurzen, eindeutigen Teil des Namens.

4. **Reiter prüfen**\
   Ein einzelner Server erscheint unter **Single Server**. Gehört Dein Server zu einem Verbund aus mehreren Karten, suchst Du ihn stattdessen im Reiter für Weltenverbunde (**World**).

> [!NOTE]
> **Welche Ports nutzt Myth of Empires?**\
> Ein Myth of Empires Server belegt mehrere Ports. Die konkreten Werte werden Deinem Server in der **Verwaltung** zugewiesen – verlass Dich immer auf die Zahlen, die dort stehen.
>
> | Port | Verwendung |
> |------|-----------|
> | **Game Port** | Der eigentliche Spielverkehr – darüber läuft Deine Verbindung zum Server |
> | **Query Port** | Darüber meldet sich Dein Server in der Serverliste und wird abgefragt |
>
> Damit Dein Server gefunden wird und Spieler beitreten können, müssen **beide** Ports erreichbar sein. Fehlt der Query Port, taucht Dein Server gar nicht erst in der Liste auf.

> [!TIP]
> Möchtest Du auf Deinem Server Adminbefehle nutzen, trägst Du Dich vorher als Admin ein: [Admin hinzufügen](/tutorials/gameserver/myth-of-empires/add-admin).
