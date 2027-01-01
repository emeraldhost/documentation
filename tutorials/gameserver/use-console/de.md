---
slug: "konsole-nutzen"
language: "de"
title: "So nutzt Du die Konsole Deines Gameservers"
description: "Die Live Konsole Deines Gameservers öffnen, Ausgaben mitlesen und Befehle direkt an den Server senden"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Konsole nutzen"
sort: 2
related: ["gameserver/set-up-scheduled-tasks", "gameserver/server-overview-and-power", "gameserver/understand-startup-errors", "gameserver/view-metrics"]
---

In der **Konsole** Deiner Serververwaltung siehst Du live, was Dein Server ausgibt, und kannst Befehle direkt an ihn senden. So prüfst Du z.B., ob Dein Server sauber startet, findest Fehlermeldungen oder führst Admin-Befehle aus, ohne selbst im Spiel zu sein.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:50](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=50s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Für die Konsole brauchst Du in Deinem Team das Recht **Konsole: Befehle senden**. Ohne dieses Recht ist der Eintrag **Konsole** in der Seitenleiste ausgegraut, und in der **Übersicht** zeigt die Box **Live Konsole** statt der Ausgaben den Hinweis „Kein Zugriff auf die Konsole“. Wende Dich dann an den Inhaber oder einen Admin Deines Teams. Mehr dazu unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Live Konsole öffnen

Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Konsole**. Dort findest Du die Box **Live Konsole** mit den aktuellen Ausgaben Deines Servers.

Die **Live Konsole** siehst Du außerdem in der **Übersicht** Deines Servers. Auch dort kannst Du direkt Befehle eingeben.

## Konsole in einem eigenen Fenster öffnen

Auf einem größeren Bildschirm, z.B. am PC oder Laptop, kannst Du die Konsole aus der Seite lösen. So behältst Du die Ausgaben im Blick, während Du in der Verwaltung weiterarbeitest.

1. **Menü öffnen**\
   Klicke oben rechts in der Box **Live Konsole** auf das Symbol **Konsole lösen**.

2. **Fensterart wählen**\
   Wähle eine der beiden Möglichkeiten:

   - **In eigenem Fenster:** Die Konsole erscheint als verschiebbares Fenster innerhalb der Verwaltung.
   - **In neuem Browser-Fenster:** Die Konsole öffnet sich in einem separaten Fenster Deines Browsers.

   ![Geöffnetes Menü des Symbols „Konsole lösen“ oben rechts in der Box „Live Konsole“ mit den Einträgen „In eigenem Fenster“ und „In neuem Browser-Fenster“ (1)](images/01-konsole-loesen.webp)

3. **Konsole zurückholen**\
   Solange die Konsole gelöst ist, zeigt die Box den Hinweis „Konsole ist gelöst“. Mit **Zurückholen** holst Du sie wieder in die Seite.

Im gelösten Fenster findest Du zusätzlich Schaltflächen zum Starten, Stoppen und Neustarten Deines Servers.

> [!TIP]
> Erscheint die Meldung „Dein Browser hat das Fenster blockiert. Erlaube Pop-ups für diese Seite.“, erlaube in Deinem Browser Pop-ups für das Dashboard und versuche es erneut.

## Befehl senden

1. **Befehl eingeben**\
   Klicke in das Eingabefeld **Befehl eingeben...** der **Live Konsole** und tippe Deinen Befehl ein.

2. **Ohne Slash eingeben**\
   Gib den Befehl ohne `/` am Anfang ein, also nur den Befehl selbst. Fährst Du mit der Maus über das Slash-Symbol links neben dem Eingabefeld, siehst Du den Hinweis „Du brauchst keinen Slash (/) einzugeben - nur der Befehl“.

3. **Absenden**\
   Drücke `Enter` oder klicke rechts auf den Senden-Button. Der Befehl wird an Deinen Server geschickt und die Antwort erscheint in der Konsole.

   ![Untere Zeilen der Live Konsole mit dem Befehl „say Der Server startet in 5 Minuten neu“ ohne Slash im Eingabefeld, dem markierten Slash-Symbol links davon (1) und dem markierten Senden-Button rechts (2)](images/02-befehl-senden.webp)

Welche Befehle es gibt, hängt vom Spiel ab. Bei Minecraft schickst Du z.B. mit diesem Befehl eine Nachricht an alle Spieler:

```text
say Der Server startet in 5 Minuten neu
```

> [!NOTE]
> Im Spiel tippst Du viele Befehle mit `/` davor in den Chat, z.B. `/op`. In der Konsole lässt Du den `/` weg und gibst nur `op` ein.

## Aktionen aus der Verwaltung in der Konsole

Manche Bereiche der Verwaltung schicken Deine Änderungen als Befehl an die Konsole, z.B. die Seite **Spieler** bei Minecraft. Machst Du dort einen Spieler zum Operator, siehst Du in der Konsole eine Meldung wie diese:

```text
System chat: Made <Name> a server operator
```

So kannst Du in der Konsole nachvollziehen, ob eine Aktion bei Deinem Server angekommen ist. Mehr zu Operatoren erfährst Du unter [Minecraft OP-Rechte vergeben](/tutorials/gameserver/minecraft/grant-op-rights).

## Meldungen in der Konsole

| Meldung | Bedeutung |
| --- | --- |
| „Konsole ist noch nicht bereit“ / „Warte auf Verbindung...“ | Die Verbindung zur Konsole wird gerade aufgebaut. Warte einen Moment. |
| „Verbindung unterbrochen, wir versuchen es erneut...“ | Die Verbindung ist abgerissen und wird automatisch neu aufgebaut. |
| „Server nicht erreichbar“ | Dein Server ist gerade nicht erreichbar. Klicke später auf **Erneut versuchen**. |
| „Server abgelaufen“ | Die Laufzeit Deines Servers ist abgelaufen, deshalb ist die Konsole aus. Der Hinweis zeigt, wie lange Du noch Zeit hast. Danach werden alle Daten endgültig gelöscht. Verlängerst Du vorher, läuft er mit allen Daten weiter. |
| „Server gesperrt“ | Dein Server wurde gesperrt. Über **Ticket erstellen** erreichst Du unseren Support. |

Wie Du einen abgelaufenen Server verlängerst, erfährst Du unter [Server verlängern](/tutorials/gameserver/renew-server).

> [!TIP]
> Befehle, die regelmäßig laufen sollen, musst Du nicht jedes Mal von Hand eingeben. Mit der Aktion **Befehl senden** lässt Du sie automatisch ausführen. Mehr dazu unter [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
