---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem QANGA Server bei"
description: "Einem QANGA Server beitreten"
tags: []
date: "2026-07-31"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["qanga"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 2
related: ["gameserver/qanga/create-backup"]
---

Deinen QANGA Server findest Du im Spiel über die **Serverliste**. Nach dem Start meldet sich Dein Server selbstständig bei Steam an und erscheint dort mit dem Namen, der in der **Verwaltung** im **Config-Editor** im Feld **Servername** hinterlegt ist.

## Verbindungsdaten finden

> [!IMPORTANT]
> Du suchst Deinen Server in der Serverliste über seinen **Namen**. Welchen Namen Dein Server verwendet, siehst und änderst Du in der **Verwaltung** Deines Servers im **Config-Editor** im Feld **Servername**.

## Server beitreten

1. **QANGA starten**\
   Starte QANGA auf Deinem PC und warte, bis das Hauptmenü geladen ist.

2. **Serverliste öffnen**\
   Öffne im Hauptmenü den Online-Modus. Du siehst nun die Liste der verfügbaren Server.

3. **Server suchen**\
   Suche in der Liste nach dem Namen Deines Servers. Bei vielen Einträgen hilft es, den Namen in die Suche einzugeben.

4. **Beitreten**\
   Wähle Deinen Server aus und bestätige den Beitritt.

5. **Passwort eingeben**\
   Ist im **Config-Editor** im Feld **Server-Passwort** ein Passwort gesetzt, gib es jetzt ein und bestätige. Leer gelassen ist Dein Server offen.

## Musst Du Ports freigeben?

> [!NOTE]
> Nein. Auf Deinem gemieteten Server ist das nicht nötig – die Ports sind bereits eingerichtet und stehen in der **Verwaltung**.
>
> Dein Server nutzt dabei zwei Ports:
>
> | Port | Verwendung |
> |------|------------|
> | **Game Port** | Über diesen Port läuft die Spielverbindung. |
> | **Query Port** | Über diesen Port meldet sich der Server bei Steam an, damit er in der Serverliste erscheint. |
>
> Beide Ports werden Dir automatisch zugewiesen.

## Server erscheint nicht in der Liste

Taucht Dein Server nach dem Start nicht sofort auf, hilft in der Regel etwas Geduld – die Anmeldung bei Steam dauert nach jedem Start einen Moment. Prüfe zusätzlich:

- Läuft der Server? In der **Verwaltung** muss der Status auf **Läuft** stehen.
- Hast Du nach einer Änderung in der Verwaltung neu gestartet? Die Einstellungen aus dem **Config-Editor** werden als Startparameter erst mit einem Neustart übernommen.
- Suchst Du nach dem exakten Namen? Die Suche in der Serverliste reagiert auf Tippfehler.
- Aktualisiere die Serverliste im Spiel, statt nur zu warten.

> [!WARNING]
> Läuft der Server, erscheint aber dauerhaft nicht in der Liste, schau in die **Konsole** Deines Servers. Fehler beim Start oder ein noch laufendes Update sind die häufigste Ursache.

> [!NOTE]
> Dein Spielfortschritt auf diesem Server liegt auf dem Server selbst. Eure gemeinsame Welt bleibt damit erhalten, auch wenn gerade niemand online ist.
