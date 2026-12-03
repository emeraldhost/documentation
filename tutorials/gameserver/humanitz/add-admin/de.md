---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem HumanitZ Server hinzu"
description: "Admin auf einem HumanitZ Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["humanitz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/humanitz/add-savegame", "gameserver/humanitz/create-backup", "gameserver/humanitz/download-savegame", "gameserver/humanitz/join-server"]
---

HumanitZ arbeitet mit einem **Admin-Passwort**: Du legst es in der Verwaltung im **Config-Editor** fest, und wer es im Spiel per Chat-Befehl eingibt, erhält Adminrechte. Eine funktionierende Admin-Liste mit SteamIDs gibt es derzeit nicht.

> [!WARNING]
> Jeder, der das Admin-Passwort kennt, hat volle Adminrechte auf Deinem Server. Gib es nur an Personen weiter, denen Du vertraust, und verwende ein anderes Passwort als das Server- und das RCON-Passwort.

## Admin-Passwort setzen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Passwort eintragen**\
   Trage im Bereich **Allgemein** im Feld **Admin-Passwort** Dein gewünschtes Passwort ein. Leerzeichen und die Zeichen `"` und `\` sind nicht erlaubt.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!IMPORTANT]
> Bei jedem Serverstart schreibt die Verwaltung den Wert aus dem Feld **Admin-Passwort** als `AdminPass` in die Datei `/HumanitZServer/GameServerSettings.ini`. Änderst Du `AdminPass` direkt in der Datei, wird Dein Eintrag beim nächsten Start überschrieben. Ändere das Passwort deshalb immer im **Config-Editor**.

## Adminrechte im Spiel freischalten

1. **Server beitreten**\
   Tritt Deinem Server bei. Wie das geht, steht unter [Server beitreten](/tutorials/gameserver/humanitz/join-server).

2. **Chat öffnen**\
   Öffne im Spiel den Chat.

3. **Befehl eingeben**\
   Gib den folgenden Befehl mit Deinem Admin-Passwort ein:

   ```text
   /AdminAccess DeinAdminPasswort
   ```

4. **Adminbefehle nutzen**\
   Ab jetzt stehen Dir die Adminbefehle zur Verfügung.

> [!NOTE]
> Die Freischaltung gilt für die aktuelle Sitzung. Nach einem Verbindungsabbruch oder einem Serverneustart gibst Du den Befehl erneut ein.

## Adminbefehle im Überblick

| Befehl | Beschreibung |
|--------|-------------|
| `/AdminAccess <Passwort>` | Adminrechte freischalten |
| `/admintag` | Admin-Tag im Chat ein- oder ausblenden |
| `/adminw` | Öffnet eine Admin-Oberfläche zum Spawnen von Gegenständen und Ändern einiger Spieleinstellungen |
| `/SuperAdmin` | Schaltet den freien Flugmodus ein oder aus – darin bist Du für andere Spieler unsichtbar |
| `/god` | Unverwundbarkeit ein- oder ausschalten |
| `/SaveGame` | Speichert den aktuellen Spielstand |
| `/Shutdown <Sekunden>` | Fährt den Server nach der angegebenen Zeit herunter |

> [!WARNING]
> `/Shutdown` beendet den Serverprozess. Prüfe danach in der Verwaltung, ob Dein Server läuft, und starte ihn bei Bedarf dort neu.

## AdminList.txt

Im Projektordner kann zusätzlich eine Datei `AdminList.txt` mit einer SteamID64 (NET-ID) pro Zeile angelegt werden:

```text
/HumanitZServer/AdminList.txt
```

> [!IMPORTANT]
> Laut der offiziellen Dokumentation hat diese Datei **derzeit keine Funktion** – sie ist dort ausdrücklich als nicht funktionierend gekennzeichnet. Vergib Adminrechte deshalb ausschließlich über das **Admin-Passwort** und `/AdminAccess`.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du eine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest. Die IDs der Spieler, die bereits auf Deinem Server waren, findest Du außerdem in der Datei `/HumanitZServer/PlayerIDMapped.txt`, in der die ID dem Spielernamen zugeordnet wird.

> [!TIP]
> Wie Du Spieler vom Server entfernst, erfährst Du unter [Spieler kicken & bannen](/tutorials/gameserver/humanitz/kick-ban-players).
