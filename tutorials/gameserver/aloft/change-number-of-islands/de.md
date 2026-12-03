---
slug: "anzahl-der-inseln-aendern"
language: "de"
title: "So änderst Du die Anzahl der Inseln auf Deinem Aloft Server"
description: "Schritt-für-Schritt-Anleitung, wie Du auf Deinem Aloft-Server die Anzahl der Inseln änderst."
tags: []
date: "2025-10-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Anzahl der Inseln ändern"
sort: 2
related: ["gameserver/aloft/add-admin", "gameserver/aloft/add-savegame", "gameserver/aloft/change-server-name", "gameserver/aloft/create-backup"]
---

> [!IMPORTANT]
> Die Anzahl der Inseln gilt nur, wenn die Welt angelegt wird: beim ersten Start oder nachdem ihr Weltordner gelöscht wurde. Eine bestehende Welt bleibt, wie sie ist.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Aloft Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Inseln-Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Neue Welt**. Dort findest Du die Einstellung **Anzahl der Inseln**.

3. **Wert ändern**\
   Wähle **Normal** (Standard), **Viele** oder **Sehr viele**. In derselben Kategorie legst Du auch fest, wie viele Inseln zu Beginn verseucht sind (**Verseuchte Inseln**) und ob die neue Welt im **Kreativmodus** startet.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**.

## Neue Welt mit der neuen Inselanzahl anlegen

Hat Dein Server bereits eine Welt, musst Du sie löschen, damit beim nächsten Start eine neue Welt mit der neuen Einstellung entsteht.

> [!WARNING]
> Dabei geht Deine bisherige Welt verloren. Erstelle vorher ein [Backup](/tutorials/gameserver/aloft/create-backup) oder lade sie herunter, siehe [Savegame herunterladen](/tutorials/gameserver/aloft/download-savegame).

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Weltordner löschen**\
   Öffne per [SFTP](/tutorials/gameserver/establish-sftp-connection) den folgenden Ordner. Liegen dort mehrere Ordner `Data` mit einer Nummer, nimm den mit der höchsten Nummer, z.B. `Data06`:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

   Lösche darin den Ordner `w_Aloft`. Das ist der Weltordner Deines Servers.

3. **Server starten**\
   Starte Deinen Server. Er legt jetzt eine neue Welt mit den Einstellungen aus der Kategorie **Neue Welt** an.
