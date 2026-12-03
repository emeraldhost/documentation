---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem The Front Server hinzu"
description: "Admin auf einem The Front Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-front"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/the-front/add-savegame", "gameserver/the-front/create-backup", "gameserver/the-front/download-savegame", "gameserver/the-front/join-server"]
---

Admins werden auf einem The Front Server über ihre **SteamID64** eingetragen – eine 17-stellige Zahl, die mit `7656` beginnt. Du trägst sie in der Verwaltung im **Config-Editor** ein.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

> [!IMPORTANT]
> Ein eingetragener Admin erhält automatisch die höchste GM-Stufe (Stufe 25).

## Admin in der Verwaltung eintragen

1. **Verwaltung öffnen**\
   Öffne die **Verwaltung** Deines Servers und wechsle zum **Config-Editor**.

2. **Admin-IDs eintragen**\
   Trage im Bereich **Admins und Schutz** in der Liste **Server-Admins** Deine SteamID64 ein. Für mehrere Admins legst Du für jede SteamID64 einen eigenen Eintrag an.

3. **Server neu starten**\
   Speichere die Änderung und starte Deinen Server neu. Die Admin-Liste wird nur beim Serverstart eingelesen.

> [!NOTE]
> Die Verwaltung übergibt die Liste bei jedem Start als Startparameter `-ServerAdminAccounts` an Deinen Server. Eine Konfigurationsdatei musst Du dafür nicht anlegen oder bearbeiten.

## Admin im Spiel nutzen

1. **Server beitreten**\
   Tritt Deinem Server bei, siehe [Server beitreten](/tutorials/gameserver/the-front/join-server).

2. **Adminmenü öffnen**\
   Drücke `Shift` + `G`. Es öffnet sich das Adminmenü, über das Du die Adminbefehle ausführst.

3. **Befehl ausführen**\
   Gib den gewünschten Befehl ein, zum Beispiel:

   ```text
   AddGM 76561198012345678 25
   ```

> [!TIP]
> **Konsole**\
> Alternativ öffnest Du die Konsole mit der Taste `` ` `` beziehungsweise `~` – auf einer englischen Tastatur die Taste links neben der `1`. Reagiert die Taste nicht, stelle Dein Tastaturlayout auf Englisch um.

## Admins im Spiel verwalten

Bist Du bereits Admin, kannst Du weitere Admins direkt im Spiel vergeben – ohne Serverneustart:

| Befehl | Beschreibung |
|--------|-------------|
| `AddGM <SteamID64> <GM-Stufe>` | Spieler zum Admin machen. Höchste Stufe ist `25`. |
| `RemoveGM <SteamID64>` | Adminrechte wieder entziehen |
| `ToggleGMTitleShow 0` | Admin-Kennzeichnung im Spiel ausblenden |
| `ToggleGMTitleShow 1` | Admin-Kennzeichnung im Spiel einblenden |

> [!NOTE]
> Ob Dein Admin-Titel für andere Spieler sichtbar ist, steuerst Du zusätzlich in der Verwaltung im **Config-Editor** im Bereich **Admins und Schutz** mit der Einstellung **Admin-Titel anzeigen** (Standard: aus). Sie setzt den Startparameter `-IsShowGmTitle`.

> [!TIP]
> Wie Du Spieler als Admin vom Server entfernst, erfährst Du unter [Spieler kicken & bannen](/tutorials/gameserver/the-front/kick-ban-players).
