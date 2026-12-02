---
slug: "welt-loeschen"
language: "de"
title: "So löschst Du eine Welt auf einem Minecraft Java Edition Server"
description: "Welt auf einem Minecraft Java Edition Server löschen"
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt löschen"
sort: 10
related: ["gameserver/minecraft/upload-world", "gameserver/minecraft/change-world-seed", "gameserver/minecraft/create-backup", "gameserver/minecraft/disable-nether"]
---

Auf der Seite **Welten** in der Verwaltung Deines Servers siehst Du alle Welten auf Deinem Server. Über das Menü (…) in der Zeile einer Welt wählst Du **Jetzt wechseln**, **Umbenennen**, **Herunterladen**, **Zurücksetzen** und **Löschen**. Außerdem legst Du dort neue Welten an.

> [!CAUTION]
> Wenn Du die Welt löschst oder zurücksetzt, kann sie nicht wiederhergestellt werden. Erstelle vorher ein [Backup](/tutorials/gameserver/create-backup), falls Du die Welt später erneut benötigst.

## Welt zurücksetzen

Möchtest Du mit einer frischen Welt unter demselben Namen neu anfangen, setzt Du die Welt zurück. Sie wird gelöscht und Minecraft erzeugt beim nächsten Start eine neue Welt mit dem Seed aus der `server.properties`. Das gilt für Deine Standardwelt. Setzt Du eine andere Welt zurück, wird sie gelöscht und erst neu erzeugt, wenn Du sie als Standard festlegst.

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Zurücksetzen wählen**\
   Öffne das Menü (…) in der Zeile der Welt und wähle **Zurücksetzen**. Es öffnet sich der Dialog **Welt zurücksetzen**. Er zeigt Dir eine Übersicht der Welt, die gelöscht wird, und ihre Größe.

   ![Seite „Welten“ mit dem geöffneten Menü der Welt world, der Eintrag „Zurücksetzen“ ist markiert](images/01-welten-menue.webp)

3. **Vorher ein Backup erstellen**\
   Lass **Vorher Backup erstellen** aktiviert. Dein kompletter Server wird dann gesichert, bevor die Welt zurückgesetzt wird. Das Backup belegt einen Deiner Backup-Plätze. Ist gerade kein Backup möglich, etwa weil alle Backup-Plätze belegt sind, ist der Schalter deaktiviert und der Dialog nennt Dir den Grund.

4. **Server danach starten**\
   Läuft Dein Server, lass **Server danach wieder starten** aktiviert, wenn er direkt nach dem Zurücksetzen wieder starten soll. Ist er gestoppt und setzt Du Deine Standardwelt zurück, aktivierst Du stattdessen **Server danach starten**, wenn er gleich danach starten soll.

5. **Welt zurücksetzen**\
   Klicke auf **Stoppen, zurücksetzen und starten**. Hast Du **Server danach wieder starten** deaktiviert, heißt der Button **Stoppen und zurücksetzen**. Ist Dein Server gestoppt, heißt er **Zurücksetzen** oder mit **Server danach starten** **Zurücksetzen und starten**. Ein laufender Server wird zuerst gestoppt, bei aktiviertem Backup-Schalter wird ein Backup erstellt und dann wird die Welt gelöscht. Startet der Server danach mit Deiner Standardwelt, erzeugt Minecraft die neue Welt und lädt sie.

   ![Dialog „Welt zurücksetzen“ für world mit den Schaltern „Vorher Backup erstellen“ (1) und „Server danach wieder starten“ (2) und dem Button „Stoppen, zurücksetzen und starten“ (3)](images/02-welt-zuruecksetzen.webp)

> [!WARNING]
> Alles in dieser Welt geht verloren: Bauten, Inventare und der Fortschritt aller Spieler. Ohne Backup lässt sich das nicht zurückholen.

> [!TIP]
> Du möchtest eine andere Welt mit neuem Seed? Ändere zuerst den Seed, siehe [Welt-Seed ändern](/tutorials/gameserver/minecraft/change-world-seed), und setze die Welt danach zurück.

## Neue Welt anlegen

Möchtest Du die alte Welt behalten, legst Du stattdessen eine neue Welt an. Die alte Welt bleibt dabei erhalten, bis Du sie löschst.

1. **Welten öffnen**\
   Wähle in der Seitenleiste **Welten**.

2. **Neue Welt starten**\
   Klicke auf **Neue Welt**. Es öffnet sich der Dialog **Neue Welt anlegen**. Minecraft erzeugt die Welt selbst beim Start, Du gibst ihr nur einen Namen.

3. **Name eintragen**\
   Gib unter **Name** einen Namen ein. Erlaubt sind Buchstaben, Ziffern, `_` und `-` mit höchstens 32 Zeichen. Die Endungen `_nether` und `_the_end` sind für Nether und Ende reserviert. Der Name wird zum Ordnernamen der Welt.

4. **Seed festlegen (optional)**\
   Trage unter **Seed** einen Seed ein, wenn Du eine bestimmte Welt erzeugen möchtest. Er wird als `level-seed` in die `server.properties` geschrieben. Weitere Optionen findest Du über **Weitere Optionen im Config-Editor**.

5. **Als Standard festlegen**\
   **Danach als Standard festlegen** ist bereits aktiviert. Läuft Dein Server, wird er gestoppt, die neue Welt als Standard festgelegt und der Server wieder gestartet. Bei diesem Start erzeugt Minecraft die Welt. Ist Dein Server gestoppt, erzeugt Minecraft die Welt beim nächsten Start und lädt sie ab dann. Deaktivierst Du den Schalter, bleibt Deine bisherige Standardwelt Standard. Läuft Dein Server, wird er gestoppt, einmal mit der neuen Welt gestartet, damit sie entsteht, und danach wieder mit der Standardwelt gestartet. Ist er gestoppt, wird er einmal gestartet, damit die Welt entsteht, und danach wieder gestoppt.

6. **Welt anlegen**\
   Läuft Dein Server und ist **Danach als Standard festlegen** aktiviert, klickst Du auf **Anlegen und neu starten**, sonst auf **Welt anlegen**. Die neue Welt erscheint danach auf der Seite **Welten**.

   ![Dialog „Neue Welt anlegen“ mit dem Namen world-2 (1), dem eingeschalteten Schalter „Danach als Standard festlegen“ (2) und dem Button „Anlegen und neu starten“ (3)](images/03-neue-welt-anlegen.webp)

## Welt über die Seite Welten löschen

1. **Welten öffnen**\
   Wähle in der Seitenleiste **Welten**.

2. **Löschen wählen**\
   Öffne das Menü (…) in der Zeile der Welt, die Du entfernen möchtest, und wähle **Löschen**.

3. **Vorher ein Backup erstellen**\
   Es öffnet sich der Dialog **Welt löschen**. Lass **Vorher Backup erstellen** aktiviert, damit Dein kompletter Server vorher gesichert wird. Ist gerade kein Backup möglich, etwa weil alle Backup-Plätze belegt sind, ist der Schalter deaktiviert und der Dialog nennt Dir den Grund.

4. **Namen eintippen**\
   Tippe zur Bestätigung den Namen der Welt in das Feld ein. Erst dann lässt sich die Welt löschen.

5. **Neustart festlegen**\
   Läuft Dein Server, legst Du mit **Server danach wieder starten** fest, ob er nach dem Löschen wieder startet.

6. **Welt löschen**\
   Klicke auf **Stoppen, löschen und starten**. Hast Du **Server danach wieder starten** deaktiviert, heißt der Button **Stoppen und löschen**. Ist Dein Server gestoppt, heißt er **Welt löschen**.

   ![Dialog „Welt löschen“ für Testwelt mit dem eingeschalteten Schalter „Vorher Backup erstellen“, dem Feld „Tippe Testwelt zur Bestätigung“ mit dem eingetippten Namen Testwelt (1) und dem Button „Stoppen, löschen und starten“ (2)](images/04-welt-loeschen.webp)

> [!IMPORTANT]
> Deine Standardwelt, also die Welt, die der Server gerade lädt, kannst Du nicht löschen. **Löschen** ist für sie deaktiviert, das Menü zeigt dann den Hinweis „Das ist Deine Standardwelt. Lege zuerst eine andere Welt als Standard fest.“ Lege also zuerst eine andere Welt als Standard fest: im Menü (…) einer anderen Welt mit **Jetzt wechseln** (bei gestopptem Server auch **Als Standard festlegen**) oder mit **Danach als Standard festlegen** beim Anlegen einer neuen Welt. Möchtest Du mit der Standardwelt neu anfangen, nutze stattdessen **Zurücksetzen**.

> [!NOTE]
> Nether und Ende gehören zu ihrer Welt und werden mit ihr gelöscht.

## Alternative: Welt per SFTP löschen

1. **Server stoppen**\
   Stoppe Deinen Minecraft Java Edition Server.

2. **SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Welt-Ordner löschen**\
   Suche im Hauptordner den Ordner der Welt, die in der `server.properties` unter `level-name` eingetragen ist (standardmäßig `world`), und lösche ihn. Auf Paper- oder Spigot-Servern liegen Nether und Ende in eigenen Ordnern. Lösche dort zusätzlich `<name>_nether` und `<name>_the_end`.

4. **Server starten**\
   Starte Deinen Server wieder. Danach wird automatisch eine neue Welt generiert.
