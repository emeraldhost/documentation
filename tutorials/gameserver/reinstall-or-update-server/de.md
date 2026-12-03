---
slug: "server-neu-installieren-oder-aktualisieren"
language: "de"
title: "So installierst Du Deinen Gameserver neu oder aktualisierst ihn"
description: "Gameserver komplett neu installieren oder nur die Serverdateien aktualisieren, was dabei gelöscht wird und was erhalten bleibt"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Neu installieren oder aktualisieren"
sort: 11
related: ["gameserver/create-backup", "gameserver/use-instances", "gameserver/understand-startup-errors", "gameserver/minecraft/change-version"]
---

Mit **Server neu installieren** setzt Du Deinen Gameserver auf einen frischen Stand zurück, zum Beispiel wenn er nach vielen Änderungen nicht mehr sauber läuft. Bei manchen Spielen gibt es zusätzlich **Server aktualisieren**: Damit lädst Du nur die aktuellen Serverdateien des Spiels neu herunter, Deine Daten bleiben erhalten.

> [!WARNING]
> Bei einer Neuinstallation werden alle Dateien Deines Servers gelöscht, also Welten, Configs, Plugins und Mods. Das lässt sich nicht rückgängig machen. Erstelle vorher ein [Backup](/tutorials/gameserver/create-backup).

## Neu installieren oder aktualisieren?

| Aktion | Was passiert | Deine Daten |
| --- | --- | --- |
| **Server neu installieren** | Alle Dateien werden gelöscht, danach wird das Spiel frisch eingerichtet. | gehen unwiderruflich verloren |
| **Server aktualisieren** | Nur die aktuellen Serverdateien des Spiels werden neu heruntergeladen. | Daten, Welten und Einstellungen bleiben erhalten |

Wähle **Server aktualisieren**, wenn Du nur die neueste Version der Serverdateien brauchst. **Server neu installieren** ist der richtige Weg, wenn Du wirklich bei null anfangen möchtest.

## Voraussetzungen

- Du brauchst im Team das Recht **Server neu installieren**. Es gilt für beide Aktionen. Fehlt es Dir, ist der Eintrag ausgegraut. Wie Rollen funktionieren, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- Dein Server ist nicht abgelaufen oder gesperrt. In diesen Fällen sind beide Aktionen gesperrt.
- Auf dem Server läuft gerade kein anderer Vorgang, zum Beispiel eine Installation, ein Instanzwechsel oder das Wiederherstellen eines Backups.

## Backup erstellen

Bevor Du etwas neu installierst oder aktualisierst, sicherst Du am besten den aktuellen Stand. Auch der Dialog empfiehlt das ausdrücklich.

1. **Backups öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Backups**.

2. **Backup anlegen**\
   Klicke auf **Backup erstellen**, gib einen Namen ein, z.B. „Vor Neuinstallation“, und bestätige.

3. **Fertigstellung abwarten**\
   Warte, bis das Backup in der Liste fertig ist, bevor Du weitermachst.

Alle Details findest Du unter [Backup erstellen](/tutorials/gameserver/create-backup).

## Server neu installieren

1. **Aktionen öffnen**\
   Öffne die Verwaltung Deines Servers und klicke oben rechts in der Kopfzeile auf das Dropdown **Aktionen**.

2. **Neuinstallation wählen**\
   Wähle **Server neu installieren**. Es öffnet sich der Dialog **Server neu installieren** mit dem Hinweis, dass alle Daten unwiderruflich verloren gehen.

   ![Geöffnetes Dropdown „Aktionen“ mit markiertem Eintrag „Server neu installieren“](images/01-aktionen-server-neu-installieren.webp)

3. **Bestätigen**\
   Klicke auf **Ja, neu installieren**, um zu starten, oder auf **Abbrechen**, um nichts zu verändern.

   ![Dialog „Server neu installieren“ mit der Warnung vor dem Datenverlust und markiertem Button „Ja, neu installieren“](images/02-neu-installieren-bestaetigen.webp)

4. **Installation abwarten**\
   Statt der gewohnten Seite siehst Du jetzt „Dein Server wird neu installiert“. Das dauert meist nur ein paar Minuten. Sobald alles fertig ist, geht es von selbst weiter.

Der Inhaber des Teams bekommt außerdem eine Benachrichtigung über die Neuinstallation. Welche Benachrichtigungen Du erhältst, stellst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications) ein.

> [!TIP]
> Möchtest Du nur einen früheren Stand zurück, ist eine Neuinstallation meist nicht nötig. Stelle stattdessen ein Backup wieder her, wie unter [Backup erstellen](/tutorials/gameserver/create-backup) beschrieben.

## Server aktualisieren

**Server aktualisieren** gibt es nur für Spiele, bei denen wir diese Aktion anbieten. Findest Du den Eintrag nicht im Dropdown **Aktionen**, steht er für Dein Spiel nicht zur Verfügung.

1. **Aktionen öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der Kopfzeile auf das Dropdown **Aktionen**.

2. **Aktualisierung wählen**\
   Wähle **Server aktualisieren**. Der Dialog **Server aktualisieren** erklärt, dass lediglich die aktuellen Serverdateien neu heruntergeladen werden.

3. **Bestätigen**\
   Klicke auf **Ja, aktualisieren**.

   ![Dialog „Server aktualisieren“ mit dem Hinweis, dass nur die aktuellen Serverdateien neu heruntergeladen werden, und markiertem Button „Ja, aktualisieren“](images/03-server-aktualisieren-bestaetigen.webp)

4. **Aktualisierung abwarten**\
   Du siehst „Dein Server wird aktualisiert“. Auch das dauert meist nur ein paar Minuten.

> [!NOTE]
> Auch beim Aktualisieren empfiehlt der Dialog ein Backup, falls etwas schiefgeht. Das gilt besonders, wenn Du Mods oder Plugins nutzt, die zu einer neuen Spielversion vielleicht noch nicht passen.

## Wenn die Installation fehlschlägt

Klappt die Einrichtung nicht, zeigt die Verwaltung „Die Installation hat nicht geklappt“. Du hast dann zwei Möglichkeiten:

- Starte die Neuinstallation noch einmal über **Aktionen** → **Server neu installieren**.
- Klicke auf **Support kontaktieren**, wenn es wiederholt nicht klappt. Der Button erscheint nur mit dem Team-Recht **Tickets erstellen**. Fehlt er, öffne ein [Support-Ticket](/tutorials/general/create-support-ticket) oder sag dem Inhaber Deines Teams Bescheid.

Wird **Weiter zum Server** angezeigt, kehrst Du damit zur Verwaltung zurück.

![Hinweis „Die Installation hat nicht geklappt“ in der Verwaltung mit den markierten Buttons „Support kontaktieren“ und „Weiter zum Server“](images/04-installation-fehlgeschlagen.webp)

Kann der Server die Neuinstallation gerade nicht starten, erscheint „Der Server kann gerade nicht neu installiert werden. Versuch es gleich noch einmal.“ Warte dann einen Moment und versuche es erneut.

## Andere Wege zu einem frischen Stand

Je nach Ziel gibt es passendere Werkzeuge als eine komplette Neuinstallation:

- **Welt neu anfangen:** Bei vielen Spielen setzt Du nur die Welt zurück und behältst alles andere, siehe [Welten und Spielstände verwalten](/tutorials/gameserver/manage-worlds).
- **Minecraft-Version wechseln:** Bei Minecraft Java Edition nutzt Du **Version ändern**, siehe [Version wechseln](/tutorials/gameserver/minecraft/change-version).
- **Anderes Spiel oder zweite Installation:** Mit Instanzen hast Du mehrere Installationen auf einem Server, siehe [Instanzen nutzen](/tutorials/gameserver/use-instances).

Startet Dein Server nach der Neuinstallation nicht, hilft Dir [Fehlermeldungen beim Serverstart verstehen](/tutorials/gameserver/understand-startup-errors) weiter. Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
