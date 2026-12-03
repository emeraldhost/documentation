---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Myth of Empires Server"
description: "Spieler auf einem Myth of Empires Server kicken und bannen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["myth-of-empires"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 6
related: ["gameserver/myth-of-empires/add-savegame", "gameserver/myth-of-empires/create-backup", "gameserver/myth-of-empires/download-savegame", "gameserver/myth-of-empires/join-server"]
---

Spieler entfernst Du auf Deinem Myth of Empires Server über Adminbefehle. Alle Befehle arbeiten mit der **SteamID64** des Spielers – eine 17-stellige Zahl, die mit `7656` beginnt.

> [!NOTE]
> Du benötigst Adminrechte, um diese Befehle nutzen zu können. Siehe [Admin hinzufügen](/tutorials/gameserver/myth-of-empires/add-admin).

> [!TIP]
> Hier findest Du eine Anleitung, wie Du eine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

> [!WARNING]
> Für Myth of Empires gibt es **keine offizielle Befehlsübersicht** des Entwicklers. Die Kick- und Ban-Befehle in dieser Anleitung stammen aus der Serveradministrations-Community. Je nach Serverversion kann es deshalb sein, dass ein Befehl bei Dir nicht wie beschrieben funktioniert.

## Spieler kicken

1. **Konsole öffnen**\
   Drücke im Spiel die Taste `~` beziehungsweise `` ` ``, um die Konsole zu öffnen.

2. **Befehl eingeben**\
   Gib den Befehl zusammen mit der SteamID64 des Spielers ein:

   ```text
   cheat KickOff 76561198012345678
   ```

3. **Bestätigen**\
   Bestätige die Eingabe. Der Spieler wird sofort vom Server getrennt, ein Serverneustart ist nicht nötig.

Ein gekickter Spieler kann jederzeit wieder beitreten. Möchtest Du ihn dauerhaft aussperren, musst Du ihn bannen.

## Spieler bannen

Zum Bannen gibt es **keinen Konsolenbefehl im Spiel**. Der Befehl dafür funktioniert nur über RCON:

```text
PrivateServerAddBlockList <SteamID64>
```

Auf Deinem Server ist RCON nur vom Server selbst aus erreichbar, Du kannst den Befehl deshalb nicht von außen absetzen (siehe Abschnitt **RCON nutzen** unten).

## Bann aufheben

```text
PrivateServerRemoveBlockList <SteamID64>
```

> [!WARNING]
> Die beiden Ban-Befehle sind **nicht Teil der offiziellen Dokumentation** von Myth of Empires. Sie stammen aus der Serveradministrations-Community und werden dort produktiv eingesetzt. Je nach Serverversion kann es deshalb sein, dass sie bei Dir nicht wie beschrieben funktionieren.

## RCON nutzen

RCON ist eine Fernwartungsverbindung, über die sich Befehle absetzen lassen, ohne im Spiel zu sein. RCON-Befehle werden **ohne** das vorangestellte `cheat` geschrieben.

Auf Deinem Server nutzt der **Dienst zum sauberen Beenden** diese Verbindung, um die Welt vor dem Stoppen zu speichern. Sie ist nur vom Server selbst aus erreichbar. Mit einem RCON-Programm von Deinem PC aus kannst Du Dich deshalb nicht verbinden, und die mit **RCON** markierten Befehle in der Übersicht unten kannst Du nicht von außen absetzen.

> [!NOTE]
> In der Verwaltung findest Du im **Config-Editor** im **Expertenmodus** im Bereich **Server** die Felder **Port des Beenden-Dienstes** (wird automatisch vergeben) und **Schlüssel des Beenden-Dienstes**. Der Schlüssel wird automatisch genutzt, Du musst dort nichts eintragen. Ein gespeicherter Schlüssel wird aus Sicherheitsgründen nicht angezeigt. Möchtest Du ihn ändern, trägst Du einen eigenen ein, speicherst und startest den Server neu. Leerzeichen sowie die Zeichen `"`, `\`, Komma und `)` sind nicht erlaubt.

## Befehle im Überblick

| Befehl | Wo | Beschreibung |
|--------|-----|-------------|
| `cheat KickOff <SteamID64>` | Konsole im Spiel | Spieler vom Server trennen |
| `KickOff <SteamID64>` | RCON | Spieler vom Server trennen |
| `PrivateServerAddBlockList <SteamID64>` | RCON | Spieler aussperren |
| `PrivateServerRemoveBlockList <SteamID64>` | RCON | Bann aufheben |
| `BroadcastNotifySysInfo "<Text>" 5 1` | RCON | Ansage an alle Spieler senden |
| `SaveWorld` | RCON | Welt sofort speichern |
| `ShutDownServer` | RCON | Server sauber herunterfahren |

> [!NOTE]
> **Keine Ban-Datei**\
> Myth of Empires legt keine Ban-Liste als Datei auf dem Server ab, die Du per SFTP bearbeiten könntest. Banns gibt es ausschließlich über die oben genannten RCON-Befehle.

> [!NOTE]
> **Keine zeitlich begrenzten Banns**\
> Ein Bann gilt so lange, bis Du ihn wieder aufhebst. Eine Angabe einer Bann-Dauer ist nicht vorgesehen.

> [!TIP]
> Dein Server startet immer mit dem Startparameter `-EnableVACBan=1`. Damit sperrt er VAC-gebannte Spieler automatisch aus, Du musst dafür nichts einstellen.
