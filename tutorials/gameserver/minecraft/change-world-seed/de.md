---
slug: "world-seed-aendern"
language: "de"
title: "So änderst Du den World-Seed auf einem Minecraft Java Edition Server"
description: "Den Seed im Config-Editor eintragen und eine neue Welt anlegen oder die aktuelle Welt zurücksetzen"
tags: []
date: "2025-06-27"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "World-Seed ändern"
sort: 11
related: ["gameserver/manage-worlds", "gameserver/use-config-editor", "gameserver/minecraft/create-backup", "gameserver/minecraft/delete-world"]
---

Der **Seed** bestimmt, wie Minecraft die Landschaft einer Welt erzeugt. Er gilt nur für neue Welten: Eine bestehende Welt bleibt so, wie sie ist. Damit Dein neuer Seed wirkt, legst Du deshalb auf der Seite **Welten** eine neue Welt an oder setzt die aktuelle Welt zurück.

## Seed im Config-Editor eintragen

Im **Config-Editor** legst Du den Seed fest, mit dem der Server seine nächste neue Welt erzeugt. Die aktuelle Welt ändert sich dadurch nicht.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Seed eintragen**\
   Suche im Bereich **Welt** das Feld **Seed**. Es trägt das Abzeichen **Neue Welt nötig**. Trag dort den gewünschten Seed ein. Lässt Du das Feld leer, steht dort **Zufällig** und der Server erzeugt einen zufälligen Seed.

   ![Config-Editor, Suche „Seed“, Karte „Welt“: das Feld „Seed“ mit dem Abzeichen „Neue Welt nötig“ und dem Wert -4172144997902289642 ist markiert](images/01-seed.webp)

3. **Speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Wähle unter **Beim Speichern** **Neu starten** oder **Gestoppt lassen** und bestätige.

Der Wert landet als `level-seed` in der Datei `server.properties`. Wirksam wird er erst, wenn Du wie unten beschrieben eine neue Welt anlegst oder die aktuelle Welt zurücksetzt.

## Neue Welt mit Seed anlegen

So entsteht eine zusätzliche Welt mit Deinem Seed. Deine bisherige Welt bleibt auf dem Server liegen, und Du kannst später zu ihr zurückwechseln.

1. **Welten öffnen**\
   Klicke in der linken Seitenleiste Deiner Serververwaltung auf **Welten**.

2. **Dialog öffnen**\
   Klicke oben auf **Neue Welt**. Es öffnet sich der Dialog **Neue Welt anlegen**.

3. **Namen eingeben**\
   Trag unter **Name** einen Namen für die Welt ein. Der Dialog zeigt Dir, welche Zeichen erlaubt sind, und prüft direkt, ob der Name frei ist.

4. **Seed eintragen**\
   Trag im Feld **Seed** den gewünschten Seed ein. Der Dialog schreibt ihn als `level-seed` in die `server.properties`, ein Wert aus dem **Config-Editor** wird dabei überschrieben. Lässt Du das Feld leer, bleibt der Seed, der schon in der `server.properties` steht, unverändert.

5. **Als Standard festlegen**\
   Lass **Danach als Standard festlegen** eingeschaltet, damit der Server die neue Welt lädt. Läuft Dein Server, stoppt die Verwaltung ihn, stellt die neue Welt als Standard ein und startet ihn wieder. Deine Spieler werden dabei kurz getrennt.

6. **Anlegen**\
   Klicke auf **Welt anlegen**. Läuft Dein Server, heißt der Button **Anlegen und neu starten**.

   ![Dialog „Neue Welt anlegen“ mit dem Namen world-2 (1), dem Seed -4172144997902289642 (2) und dem eingeschalteten Schalter „Danach als Standard festlegen“ (3)](images/02-neue-welt-anlegen.webp)

Minecraft erzeugt die neue Welt beim Start des Servers mit Deinem Seed. Ist Dein Server gestoppt, steht bis dahin in der Tabelle unter dem Namen der Welt, dass sie beim nächsten Start erzeugt wird.

## Aktuelle Welt zurücksetzen

Möchtest Du keine zusätzliche Welt, sondern Deine aktuelle Welt durch eine neue ersetzen, setzt Du sie zurück. Die Welt wird dabei gelöscht, Nether und Ende gehören zur Welt und werden mit ihr gelöscht. Beim nächsten Start erzeugt Minecraft eine neue Welt mit dem Seed aus der `server.properties`. Trag den gewünschten Seed deshalb vorher im **Config-Editor** ein.

> [!CAUTION]
> Beim Zurücksetzen gehen Bauten, Inventare und der Fortschritt aller Spieler in dieser Welt verloren. Ohne Backup lässt sich das nicht zurückholen. Sag Deinen Spielern am besten vorher Bescheid.

1. **Welten öffnen**\
   Klicke in der linken Seitenleiste Deiner Serververwaltung auf **Welten**.

2. **Zurücksetzen wählen**\
   Klicke in der Zeile Deiner Welt mit dem Status **Aktiv** auf das Menü (**…**) und wähle **Zurücksetzen**. Es öffnet sich der Dialog **Welt zurücksetzen**. Unter **Wird gelöscht** siehst Du, welche Ordner entfernt werden.

3. **Backup erstellen lassen**\
   Lass **Vorher Backup erstellen** eingeschaltet. Die Verwaltung sichert dann den ganzen Server in einen freien Backup-Platz, bevor sie die Welt löscht. Ist gerade kein Backup möglich, z.B. weil alle Backup-Plätze belegt sind, lässt sich der Schalter nicht einschalten und der Dialog nennt Dir den Grund. Lösche dann zuerst unter **Backups** ein altes Backup, wenn Du vorher sichern willst.

4. **Neustart festlegen**\
   Läuft Dein Server, startet ihn **Server danach wieder starten** nach dem Zurücksetzen automatisch. Ist er gestoppt, kannst Du ihn mit **Server danach starten** direkt starten lassen.

5. **Bestätigen**\
   Klicke auf den Button, der Dir den Ablauf nennt, z.B. **Stoppen, zurücksetzen und starten** oder **Zurücksetzen**.

   ![Dialog „Welt zurücksetzen“ für world mit der Liste „Wird gelöscht“ (1), dem Schalter „Vorher Backup erstellen“ (2) und dem Button „Stoppen, zurücksetzen und starten“ (3)](images/03-welt-zuruecksetzen.webp)

## Ohne die Seite Welten

Fehlt in Deiner Seitenleiste der Eintrag **Welten**, z.B. weil Dir im Team das passende Recht fehlt, kannst Du die Welt auch von Hand löschen.

> [!CAUTION]
> Ein gelöschter Weltordner lässt sich ohne Backup nicht wiederherstellen. Erstelle vorher ein [Backup](/tutorials/gameserver/minecraft/create-backup).

1. **Seed eintragen**\
   Trag den Seed wie oben beschrieben im **Config-Editor** ein und wähle beim Speichern **Gestoppt lassen**. Ist Dein Server schon gestoppt, speichert der **Config-Editor** direkt.

2. **Weltordner löschen**\
   Öffne in der linken Seitenleiste den **Datei-Browser** oder verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection). Lösche im Hauptverzeichnis den Ordner Deiner Welt. Wie er heißt, steht im **Config-Editor** im Bereich **Welt** unter **Weltname**, standardmäßig `world`. Gibt es daneben Ordner mit den Endungen `_nether` und `_the_end`, lösche sie ebenfalls.

   ![Datei-Browser im Hauptverzeichnis, die Ordner world, world_nether und world_the_end sind markiert](images/04-weltordner.webp)

3. **Server starten**\
   Starte Deinen Server. Er erzeugt eine neue Welt mit Deinem Seed.

> [!TIP]
> Alle Möglichkeiten der Weltenverwaltung findest Du unter [Welten und Spielstände verwalten](/tutorials/gameserver/manage-worlds). Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
