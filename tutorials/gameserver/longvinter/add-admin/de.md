---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Longvinter Server hinzu"
description: "Admin auf einem Longvinter Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["longvinter"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/longvinter/add-savegame", "gameserver/longvinter/create-backup", "gameserver/longvinter/download-savegame", "gameserver/longvinter/join-server"]
---

Admins legst Du auf Deinem Longvinter Server in der Verwaltung im **Config-Editor** fest. Eingetragen wird die **EOS Account ID** des Spielers – eine 32-stellige Zeichenfolge aus Ziffern und Kleinbuchstaben.

> [!IMPORTANT]
> In der `Game.ini` heißt der Schlüssel zwar `AdminSteamID`, er erwartet aber trotzdem die **EOS Account ID** und **nicht** die SteamID64. Eine 17-stellige SteamID64 nimmt das Feld im **Config-Editor** deshalb nicht an.

## EOS Account ID finden

1. **Longvinter starten**\
   Starte Longvinter auf Deinem PC.

2. **Einstellungen öffnen**\
   Öffne im Hauptmenü die **Options**.

3. **ID ablesen**\
   Wechsle auf den Reiter **General** und scrolle nach unten. Dort steht die **EOS Account ID** Deines Kontos – kopiere sie.

> [!TIP]
> Jeder Spieler kann seine eigene EOS Account ID auf diesem Weg selbst ablesen und Dir schicken. Ohne diese ID kannst Du niemanden zum Admin machen. Bist Du bereits Admin, kannst Du die EOS ID eines Spielers im Spiel auch per Rechtsklick auf den Spieler kopieren.

## Admin eintragen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **EOS Account ID eintragen**\
   Trage die ID im Bereich **Allgemein** im Feld **Admins (EOS-IDs)** ein:

   ```text
   000000000000000000000000aaaaaaaa
   ```

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu. Adminrechte werden nur beim Serverstart eingelesen.

> [!WARNING]
> Trage Admins nicht direkt in der `Game.ini` ein. Die Verwaltung schreibt den Schlüssel `AdminSteamID` bei jedem Serverstart mit dem Wert aus dem Feld **Admins (EOS-IDs)** neu, eine Änderung in der Datei geht dabei verloren.

## Mehrere Admins eintragen

Mehrere Admins schreibst Du in dasselbe Feld und trennst sie durch **genau ein Leerzeichen**:

```text
000000000000000000000000aaaaaaaa 000000000000000000000000bbbbbbbb
```

> [!WARNING]
> Trenne die IDs **nicht** durch Kommas oder Zeilenumbrüche. Das Feld nimmt nur IDs an, die durch ein Leerzeichen getrennt sind.

## Admin-Panel im Spiel öffnen

1. **Server beitreten**\
   Verbinde Dich mit Deinem Server – siehe [Server beitreten](/tutorials/gameserver/longvinter/join-server).

2. **Menü öffnen**\
   Drücke im Spiel `ESC`.

3. **Admin panel öffnen**\
   Klicke oben links auf **Admin panel**. Der Eintrag erscheint nur, wenn Deine EOS Account ID korrekt hinterlegt ist.

> [!NOTE]
> Wird das **Admin panel** nicht angezeigt, prüfe die ID im Feld **Admins (EOS-IDs)** auf Tippfehler und starte den Server neu.

> [!TIP]
> Wie Du als Admin Spieler vom Server entfernst, erfährst Du unter [Spieler kicken & bannen](/tutorials/gameserver/longvinter/kick-ban-players).
