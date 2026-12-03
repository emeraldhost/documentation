---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Arma 3 Server"
description: "Spieler auf einem Arma 3 Server kicken und bannen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-3"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 7
related: ["gameserver/arma-3/add-savegame", "gameserver/arma-3/create-backup", "gameserver/arma-3/download-savegame", "gameserver/arma-3/join-server"]
---

Spieler kannst Du auf zwei Wegen entfernen: direkt im Spiel über die Chat-Konsole oder von außerhalb über BattlEye RCON – auch dann, wenn Du selbst gerade nicht auf dem Server bist.

> [!NOTE]
> Für die Befehle im Spiel benötigst Du Adminrechte. Siehe [Admin hinzufügen](/tutorials/gameserver/arma-3/add-admin).

## Befehle im Spiel nutzen

1. **Als Admin anmelden**\
   Öffne im Spiel mit der Taste `/` die Chat-Konsole und melde Dich als Admin an:

   ```text
   #login deinAdminPasswort
   ```

2. **Spieler kicken**\
   Trenne einen Spieler vom Server. Du kannst den Spielernamen, die ID oder die Spielernummer angeben:

   ```text
   #kick Spielername
   ```

   Der Spieler wird sofort getrennt, kann aber jederzeit wieder beitreten.

3. **Spieler bannen**\
   Sperre einen Spieler dauerhaft aus. Bei `#exec` müssen Name beziehungsweise ID in Anführungszeichen stehen:

   ```text
   #exec ban "Spielername"
   ```

   Die ID des Spielers wird dabei in die Ban-Liste `ban.txt` im Hauptverzeichnis Deines Servers eingetragen.

4. **Bann aufheben**\
   Hebe einen Bann wieder auf. Hier funktioniert ausschließlich die UID des Spielers, nicht sein Name:

   ```text
   #exec unban "76561198012345678"
   ```

## Befehle im Überblick

| Befehl | Beschreibung |
|--------|--------------|
| `#kick <Name/ID>` | Spieler vom Server trennen |
| `#exec ban "<Name/ID>"` | Spieler dauerhaft aussperren |
| `#exec unban "<UID>"` | Bann wieder aufheben – nur über die UID möglich |
| `#lock` | Server sperren – niemand kann mehr beitreten |
| `#unlock` | Sperre wieder aufheben |

> [!WARNING]
> Bearbeite die Ban-Dateien Deines Servers nicht von Hand. Nutze zum Entbannen `#exec unban` beziehungsweise die RCON-Befehle – so bleibt die Liste in einem gültigen Zustand.

## BattlEye RCON einrichten

Über RCON verwaltest Du Spieler von Deinem PC aus, ohne selbst im Spiel zu sein. RCON läuft bei Arma 3 ausschließlich über BattlEye.

> [!IMPORTANT]
> RCON funktioniert nur, wenn BattlEye auf Deinem Server aktiv ist. Nach der Installation ist BattlEye eingeschaltet.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Config-Editor öffnen**\
   Navigiere in der Verwaltung zum **Config-Editor**.

3. **BattlEye prüfen**\
   Stelle sicher, dass im Bereich **Sicherheit und Mods** der Schalter **BattlEye** eingeschaltet ist.

4. **RCON-Passwort setzen**\
   Wechsle in den **Expertenmodus** und trage im Bereich **Server** im Feld **RCON-Passwort** ein Passwort ein. Erlaubt sind nur Buchstaben und Zahlen. Bleibt das Feld leer, ist RCON ausgeschaltet.

5. **RCON-Port ablesen**\
   Im Feld **RCON-Port** darunter siehst Du den Port, über den RCON-Tools Deinen Server erreichen. Er wird automatisch vergeben und lässt sich nicht ändern.

6. **Server starten**\
   Speichere die Einstellungen und starte Deinen Server.

7. **Mit RCON verbinden**\
   Verbinde Dich mit einem RCON-Tool wie [BattleWarden](https://battlewarden.net/) und trage die IP-Adresse Deines Servers, den RCON-Port sowie das RCON-Passwort ein.

> [!NOTE]
> RCON-Passwort und RCON-Port schreibt die Verwaltung bei jedem Start in die Dateien `beserver.cfg` und `beserver_x64.cfg` im Ordner `battleye/launch`. Änderst Du diese Einträge direkt in den Dateien, hat das keine Wirkung.

## RCON-Befehle

| Befehl | Beschreibung |
|--------|--------------|
| `players` | Zeigt alle verbundenen Spieler mit Spielernummer, GUID und Ping |
| `kick [Spielernummer] [Grund]` | Trennt einen Spieler vom Server |
| `ban [Spielernummer] [Dauer] [Grund]` | Bannt einen verbundenen Spieler über seine GUID, `0` bedeutet dauerhaft |
| `addBan [GUID oder IP] [Dauer] [Grund]` | Bannt einen Spieler, der gerade nicht verbunden ist |
| `bans` | Listet alle aktiven Banns mit ihrer Ban-Nummer auf |
| `removeBan [Ban-Nummer]` | Hebt einen einzelnen Bann auf |
| `loadBans` | Lädt die Ban-Liste neu ein |
| `writeBans` | Entfernt abgelaufene Banns aus der Liste |
| `say [Spielernummer] [Nachricht]` | Sendet eine Nachricht, `-1` schickt sie an alle |

> [!TIP]
> **Bann über RCON aufheben**\
> Führe zuerst `bans` aus und notiere Dir die Nummer des Eintrags. Anschließend hebst Du den Bann mit `removeBan <Ban-Nummer>` auf.

> [!NOTE]
> Die Spielernummern aus `players` gelten nur für die aktuelle Sitzung. Prüfe sie deshalb direkt vor jedem `kick` oder `ban` erneut.
