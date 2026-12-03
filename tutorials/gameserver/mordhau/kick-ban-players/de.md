---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Mordhau Server"
description: "Spieler auf einem Mordhau Server kicken und bannen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["mordhau"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 5
related: ["gameserver/mordhau/add-admin", "gameserver/mordhau/add-mods", "gameserver/mordhau/create-backup", "gameserver/mordhau/join-server"]
---

Spieler entfernst Du auf einem Mordhau Server über **RCON**. Damit verwaltest Du Deinen Server von Deinem PC aus, ohne selbst im Spiel zu sein. RCON ist ab Werk deaktiviert und muss einmalig eingerichtet werden.

> [!WARNING]
> Die Konsole in der **Verwaltung** ist keine Befehlszeile für Mordhau. Kick- und Bann-Befehle nimmt der Server ausschließlich über RCON entgegen – in der Serverkonsole eingetippt passiert nichts.

## RCON einrichten

1. **Port wählen**\
   RCON benötigt einen eigenen Port. Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Netzwerk**. Wähle im Abschnitt **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Nutze keinen Port aus dem Abschnitt **Spiel-Ports**, diese verwendet Dein Server selbst.

   > [!NOTE]
   > RCON läuft bei Mordhau über **TCP**, nicht über UDP. Der Port unterscheidet sich also von Game Port, Query Port und Beacon Port. Fehlt der Abschnitt **Frei nutzbare Ports**, sind Deinem Server keine frei nutzbaren Ports zugewiesen. Melde Dich in dem Fall über ein [Support-Ticket](/tutorials/general/create-support-ticket).

2. **RCON-Passwort festlegen**\
   Navigiere zum **Config-Editor**, wechsle in den **Expertenmodus** und trage im Feld **RCON-Passwort** ein eigenes, sicheres Passwort ein. Leerzeichen sowie die Zeichen `"` und `\` sind nicht erlaubt. Speichere die Einstellung.

   > [!NOTE]
   > Die Verwaltung schreibt das Passwort bei jedem Start als `RconPassword` in die `Game.ini`. Ein Wert, den Du direkt in der Datei einträgst, wird dabei überschrieben.

3. **Server stoppen**\
   Stoppe Deinen Server über die **Verwaltung**.

   > [!WARNING]
   > Bearbeite die `Game.ini` ausschließlich bei gestopptem Server. Mordhau schreibt die Datei beim Beenden komplett neu – Änderungen im laufenden Betrieb gehen dabei verloren.

4. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

5. **Game.ini öffnen**\
   Öffne folgende Datei:

   ```text
   /Mordhau/Saved/Config/LinuxServer/Game.ini
   ```

6. **RCON aktivieren**\
   Trage im Abschnitt `[/Script/Mordhau.MordhauGameSession]` den gewählten Port ein:

   ```ini
   [/Script/Mordhau.MordhauGameSession]
   RconPort=DeinRconPort
   RconTimeout=120.000000
   ```

   > [!IMPORTANT]
   > Steht bei `RconPort` eine `0`, ist RCON deaktiviert. Wer das RCON-Passwort kennt, hat die volle Kontrolle über Deinen Server. Gib es deshalb nicht weiter.

7. **Server starten**\
   Speichere die Datei und starte Deinen Server.

8. **Mit RCON verbinden**\
   Verbinde Dich mit einem RCON-Tool, das das Source-RCON-Protokoll unterstützt. Trage dort die IP-Adresse Deines Servers, den RCON-Port und das RCON-Passwort ein.

## Spieler auflisten

Für Kick und Bann brauchst Du die **PlayFab-ID** des Spielers. Diese liefert Dir folgender Befehl:

```text
playerlist
```

Der Server gibt pro Zeile die PlayFab-ID und den Spielernamen aus.

> [!NOTE]
> `playerlist` zeigt nur Spieler, die gerade verbunden sind. Notiere Dir die ID also, solange der Spieler noch online ist.

## Spieler kicken

```text
kick <PlayFabID> <Grund>
```

Der Spieler wird sofort vom Server getrennt, kann aber jederzeit wieder beitreten.

## Spieler bannen

```text
ban <PlayFabID> <Dauer> <Grund>
```

Die **Dauer wird in Minuten** angegeben. Trägst Du `0` ein, gilt der Bann dauerhaft.

> [!TIP]
> **Beispiel**
>
> ```text
> ban 909275ECE8FEDDB 1440 Teamkilling
> ```
>
> Dieser Bann gilt für 1440 Minuten, also 24 Stunden.

## Bann aufheben

```text
unban <PlayFabID>
```

Mit `banlist` siehst Du vorher alle aktiven Banns mit ihrer verbleibenden Dauer.

> [!WARNING]
> Bearbeite die Bann- und Mute-Listen in der `Game.ini` nicht von Hand. Der Server pflegt diese Einträge selbst – hebe Banns ausschließlich über `unban` auf.

## Spieler stummschalten

```text
mute <PlayFabID> <Minuten>
```

```text
unmute <PlayFabID>
```

Mit `mutelist` rufst Du alle aktuell stummgeschalteten Spieler ab.

## Befehle im Überblick

| Befehl | Beschreibung |
|--------|--------------|
| `playerlist` | Zeigt alle verbundenen Spieler mit PlayFab-ID und Namen |
| `kick <ID> <Grund>` | Trennt einen Spieler vom Server |
| `ban <ID> <Minuten> <Grund>` | Sperrt einen Spieler aus, `0` bedeutet dauerhaft |
| `unban <ID>` | Hebt einen Bann auf |
| `banlist` | Listet alle aktiven Banns mit Dauer auf |
| `mute <ID> <Minuten>` | Schaltet einen Spieler stumm |
| `unmute <ID>` | Hebt die Stummschaltung auf |
| `mutelist` | Listet alle stummgeschalteten Spieler auf |
| `addadmin <ID>` | Trägt einen Spieler als Admin ein |
| `removeadmin <ID>` | Entfernt einen Admin |
| `adminlist` | Zeigt alle Admins an |
| `say <Text>` | Sendet eine Nachricht an alle Spieler |
| `changelevel <Karte>` | Wechselt die Karte |
| `killplayer <ID>` | Tötet einen Spieler im Spiel |
| `info` | Zeigt Informationen zum Server an |

> [!TIP]
> Wie Du dauerhafte Adminrechte vergibst, erfährst Du unter [Admin hinzufügen](/tutorials/gameserver/mordhau/add-admin).

> [!NOTE]
> Die `Game.ini` wird bereits bei der Installation Deines Servers angelegt, zunächst nur mit wenigen Einträgen. Die übrigen Einträge schreibt Mordhau hinein, wenn Dein Server einmal gestartet und wieder gestoppt wurde. Fehlt ein Eintrag, den Du ändern möchtest, starte Deinen Server einmal und stoppe ihn wieder.
