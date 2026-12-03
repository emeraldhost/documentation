---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Enshrouded Server hinzu"
description: "Anleitung zum Hochladen Deiner Eigenen Welt auf einen Enshrouded-Server"
tags: []
date: "2024-03-05"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 6
related: ["gameserver/enshrouded/add-admin", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded hat genau eine Welt pro Server. Möchtest Du Deine eigene Welt aus dem Einzelspieler oder von einem anderen Server weiterspielen, ersetzt Du damit die Welt Deines Servers. Am einfachsten geht das in der Verwaltung auf der Seite **Welten**.

> [!WARNING]
> Die hochgeladene Welt ersetzt die bisherige Welt Deines Servers komplett. Erstelle vorher ein [Backup](/tutorials/gameserver/enshrouded/create-backup), wenn Du die bisherige Welt behalten möchtest.

## Deine Welt auf dem PC finden

Deine Einzelspieler-Welten liegen auf Deinem PC in diesem Ordner:

```text
%USERPROFILE%\Saved Games\keen games\Enshrouded\default
```

Eine Welt ist dort eine Datei mit der Endung `.ksd`.

## Welt in der Verwaltung hochladen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Ersetzen wählen**\
   Klicke in der Karte Deiner Welt auf **Ersetzen**. Es öffnet sich der Dialog **Welt ersetzen**.

3. **Datei auswählen**\
   Wähle Deine `.ksd`-Datei aus oder ziehe sie in das Feld **Datei hierher ziehen**. Eine `.zip` mit der Datei geht auch.

4. **Ersetzen bestätigen**\
   Entscheide, ob die Verwaltung vorher ein Backup erstellt und den Server danach wieder startet, und bestätige. Läuft Dein Server, stoppt die Verwaltung ihn dafür kurz.

Den Dateinamen musst Du nicht anpassen: Enshrouded lädt auf dem Server nur die Datei `world0.ksd`, deshalb benennt die Verwaltung jede hochgeladene `.ksd`-Datei automatisch so um. Die bisherige Welt bekommst Du danach nur über ein Backup zurück.

> [!NOTE]
> **Welt aus Early Access**\
> Eine ältere Welt im alten Format (Dateien wie `3ad85aea` und `3ad85aea_info`) kannst Du ebenfalls hochladen, am besten mit allen zugehörigen Dateien in einer `.zip`. Der Server wandelt sie beim nächsten Start in das neue Format um. Das dauert ein bis zwei Minuten.

Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

## Welt per SFTP hochladen

Ist Deine Welt größer als das Upload-Limit, lädst Du sie per SFTP hoch.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Ein laufender Server würde Deinen Upload beim Speichern überschreiben.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Datei umbenennen und hochladen**\
   Benenne Deine `.ksd`-Datei in `world0.ksd` um und lade sie in den Ordner `savegame` hoch. Ersetze dabei die vorhandene `world0.ksd`.

4. **Server starten**\
   Starte Deinen Server. Er lädt jetzt Deine Welt.
