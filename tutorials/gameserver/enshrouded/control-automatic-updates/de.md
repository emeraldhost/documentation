---
slug: "automatische-updates-steuern"
language: "de"
title: "So steuerst Du die automatischen Updates Deines Enshrouded Servers"
description: "Automatische Updates auf einem Enshrouded Server steuern"
tags: []
date: "2026-08-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Automatische Updates steuern"
sort: 2
related: ["gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/create-backup", "gameserver/enshrouded/download-savegame"]
---

Dein Enshrouded Server kann sich bei jedem Start selbst auf die aktuelle Version bringen. In der Verwaltung entscheidest Du im **Config-Editor** mit zwei Schaltern, ob das passiert – und ob die Serverdateien dabei zusätzlich auf Vollständigkeit geprüft und repariert werden.

| Schalter | Standard | Bedeutung |
|------|----------|-----------|
| **Automatische Updates** | ein | Eingeschaltet sucht der Server bei jedem Start nach einer neuen Version und lädt sie, ausgeschaltet bleibt die installierte Version unverändert |
| **Serverdateien beim Start prüfen** (Expertenmodus) | aus | Eingeschaltet werden die vorhandenen Serverdateien beim Update zusätzlich geprüft, fehlende oder veränderte Dateien werden neu geladen |

Beide Schalter findest Du im **Config-Editor** in der Kategorie **Server**. **Serverdateien beim Start prüfen** siehst Du erst, wenn Du in den **Expertenmodus** wechselst.

> [!NOTE]
> Erstelle vor jedem Update und vor jedem Prüfen ein Backup: [Backup erstellen](/tutorials/gameserver/enshrouded/create-backup). So kannst Du Deine Welt und Deine Konfiguration wiederherstellen, falls dabei etwas schiefgeht.

## Automatische Updates ein- oder ausschalten

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schalter setzen**\
   Schalte **Automatische Updates** ein, um automatische Updates zu nutzen, oder aus, um sie abzuschalten.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## Wann Du automatische Updates abschalten solltest

- **Kein Versionssprung mitten in einer Session**\
  Jeder Neustart lädt sonst eine bereits erschienene neue Version nach. Solange **Automatische Updates** ausgeschaltet ist, bleibt Dein Server auf der Version, die gerade installiert ist.

- **Ein Patch macht Dir Probleme**\
  Läuft Dein Server auf einer Version, mit der alles funktioniert, hältst Du ihn mit ausgeschalteten automatischen Updates genau dort fest, bis Keen Games nachbessert. Das Ausschalten verhindert allerdings nur kommende Updates: Ein bereits installiertes Update lässt sich darüber nicht rückgängig machen.

> [!TIP]
> Ob ein Patch Deinen Server überhaupt betrifft, steht im Changelog: Keen Games schreibt bei reinen Client-Hotfixes ausdrücklich dazu, dass die dedizierten Server kein Update benötigen („Dedicated servers do not require an update“).

> [!WARNING]
> Lass **Automatische Updates** nur vorübergehend ausgeschaltet. Deine Mitspieler bekommen die neue Version über Steam automatisch. Läuft Dein Server dann noch auf der alten Version, weist der Server-Browser ihn als „Version mismatch“ aus – gemeinsam spielen könnt ihr erst wieder, wenn Server und Spiel auf derselben Version sind. Schalte die Einstellung deshalb rechtzeitig wieder ein.

## Serverdateien prüfen

Wenn Dein Server nach einem Update oder nach einem abgebrochenen Download nicht mehr startet, können Serverdateien fehlen oder beschädigt sein. Beim Prüfen werden sie wiederhergestellt.

> [!WARNING]
> Das Prüfen läuft nur mit, wenn **Automatische Updates** eingeschaltet ist. Ist **Automatische Updates** ausgeschaltet, wird beim Start nichts geprüft – egal, wie **Serverdateien beim Start prüfen** steht.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den **Expertenmodus**.

3. **Prüfen aktivieren**\
   Schalte **Serverdateien beim Start prüfen** und **Automatische Updates** ein. Speichere die Einstellungen.

4. **Server neu starten**\
   Starte Deinen Server neu. Der Start dauert diesmal deutlich länger, weil jede einzelne Datei geprüft wird.

5. **Prüfen wieder abschalten**\
   Schalte **Serverdateien beim Start prüfen** wieder aus, sobald Dein Server sauber läuft.

> [!WARNING]
> Lass das Prüfen nicht dauerhaft eingeschaltet. Jeder Start prüft dann erneut alle Dateien und Dein Server braucht spürbar länger, bis er erreichbar ist.

## Was beim Prüfen passiert

Steam vergleicht jede installierte Datei mit der Vorgabe aus der Server-App und ersetzt alles, was fehlt oder verändert wurde. Dateien, die nicht zur Installation gehören, bleiben dabei unangetastet.

Für Dich heißt das:

- **Dein Spielstand bleibt erhalten**\
  Die Welt liegt im Ordner `savegame` (in der `enshrouded_server.json` als `saveDirectory` mit dem Wert `./savegame` eingetragen) und gehört damit nicht zur Steam-Installation.

- **Deine Konfiguration bleibt erhalten**\
  Die `enshrouded_server.json` gehört nicht zur Steam-Installation und wird beim Prüfen nicht zurückgesetzt. Deine Rollen und Passwörter aus [Server Passwort ändern](/tutorials/gameserver/enshrouded/change-server-password) bleiben also bestehen.

- **Veränderte Spieldateien werden überschrieben**\
  Alles, was zur Installation der Server-App gehört, wird auf den Auslieferungszustand zurückgesetzt.

> [!TIP]
> Wenn Dein Server nach dem Prüfen zwar startet, aber weiter ruckelt oder lagt, hilft Dir die Anleitung [Performance-Probleme auf Enshrouded Servern](/tutorials/gameserver/enshrouded/performance-problems-on-enshrouded-servers) weiter.
