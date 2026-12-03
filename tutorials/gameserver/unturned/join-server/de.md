---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Unturned Server bei"
description: "Einem Unturned Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["unturned"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 6
related: ["gameserver/unturned/add-savegame", "gameserver/unturned/create-backup", "gameserver/unturned/download-savegame", "gameserver/unturned/kick-ban-players"]
---

Unturned bietet Dir zwei zuverlässige Wege auf Deinen Server: die **Direktverbindung** über IP-Adresse und Port oder den **Server Code**. Im öffentlichen Serverbrowser taucht Dein Server nur auf, wenn ein Steam Game Server Login Token (GSLT) hinterlegt ist.

## Verbindungsdaten finden

> [!IMPORTANT]
> Die IP-Adresse und den Port Deines Servers findest Du in der **Verwaltung** in der Adresse Deines Servers. Diesen Port nennt Unturned **Query Port**, und genau ihn trägst Du im Spiel ein – nicht den Game Port. Das ist der häufigste Grund, warum ein Beitritt scheitert.

## Direkt über die IP verbinden

1. **Unturned starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Verbindungsfenster öffnen**\
   Wähle im Hauptmenü **Play** und wechsle auf **Connect**.

3. **Serverdaten eintragen**\
   Fülle die Felder mit den Daten aus Deiner Verwaltung:

   | Feld | Eintrag |
   |------|---------|
   | **Host** | IP-Adresse Deines Servers |
   | **Port** | **Query Port** Deines Servers |
   | **Password** | Server-Passwort, falls eines gesetzt ist |

4. **Verbinden**\
   Klicke auf **Connect**. Dein Charakter wird auf dem Server gespeichert – beim nächsten Beitritt spielst Du dort weiter.

> [!WARNING]
> Trage im Feld **Port** den Query Port ein, nicht den Game Port. Der Query Port ist bei Unturned der Port, über den Dein Server abgefragt wird – und damit der Wert für die Direktverbindung.

## Über den Server Code

Statt IP und Port kannst Du auch den **Server Code** verwenden – eine 17-stellige Zahl, die Du einfach in das Feld **Host** einträgst. Ein Port ist dann nicht nötig.

1. **Server Code auslesen**\
   Starte Deinen Server und sieh in der **Konsole** der Verwaltung nach. Dort wird der Code beim Start ausgegeben.

2. **Code eintragen**\
   Öffne im Spiel **Play → Connect** und trage den Code in das Feld **Host** ein. Das Feld **Port** bleibt leer.

3. **Verbinden**\
   Klicke auf **Connect**.

> [!NOTE]
> Der Server Code ändert sich bei jedem Neustart Deines Servers – es sei denn, Du hast ein GSLT hinterlegt. Außerdem siehst Du vor dem Beitritt keine Serverinformationen, weil diese nur über die IP-Adresse abgefragt werden können. Für einen dauerhaften Link zu Deinem Server ist die Direktverbindung über IP und Query Port die bessere Wahl.

## Im Serverbrowser erscheinen

Server ohne GSLT gelten als „anonym“ und werden in der öffentlichen Internet-Serverliste **nicht** angezeigt. Du erreichst sie weiterhin per Direktverbindung, findest sie aber nicht über die Suche im Spiel.

1. **Token erstellen**\
   Öffne [steamcommunity.com/dev/managegameservers](https://steamcommunity.com/dev/managegameservers) und erstelle ein Token mit der **App ID 304930**.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Token hinterlegen**\
   Trage das Token in der Verwaltung im **Config-Editor** im Bereich **Server** im Feld **Game Server Login Token** ein.

   > [!NOTE]
   > Die Verwaltung übergibt das Token bei jedem Start als Startparameter an Deinen Server. Ein Eintrag `GSLT` in der `Commands.dat` hat deshalb keine Wirkung.

4. **Server starten**\
   Speichere die Änderung und starte Deinen Server. Er erscheint nun in der Internet-Serverliste.

## Welche Ports nutzt Unturned?

> [!NOTE]
> Ein Unturned-Server belegt immer **zwei aufeinanderfolgende Ports**:
>
> | Port | Verwendung |
> |------|------------|
> | **Query Port** | Serverabfragen und Serverliste – diesen Port trägst Du im Spiel ein |
> | **Game Port** | Der Spielverkehr selbst. Er liegt immer genau einen Port über dem Query Port |
>
> In der **Verwaltung** siehst Du in der Adresse Deines Servers den Query Port.

> [!WARNING]
> **Server wird nicht gefunden**\
> Kommt keine Verbindung zustande, prüfe der Reihe nach:
>
> - Läuft Dein Server? Sieh in der Konsole der Verwaltung nach.
> - Hast Du wirklich den **Query Port** eingetragen und nicht den Game Port?
> - Suchst Du im Serverbrowser, obwohl kein GSLT hinterlegt ist? Dann nutze die Direktverbindung.
