---
slug: "server-konfigurieren"
language: "de"
title: "So konfigurierst Du Deinen Counter-Strike 2 Server"
description: "Counter-Strike 2 Server konfigurieren"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server konfigurieren"
sort: 5
related: ["gameserver/counter-strike-2/change-game-mode", "gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/create-backup", "gameserver/counter-strike-2/join-server"]
---

Die Einstellungen Deines Counter-Strike 2 Servers findest Du an zwei Stellen:

- in der Verwaltung Deines Servers im **Config-Editor** – hier legst Du Servername, Passwörter, Spielmodus, Startkarte sowie die wichtigsten Runden-, Team- und Bot-Regeln fest
- in den Config-Dateien im Verzeichnis `/game/csgo/cfg/` – hier stellst Du alles Weitere ein

## Einstellungen im Config-Editor

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Werte anpassen**\
   Passe die gewünschten Felder an (siehe Tabelle unten).

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

### Verfügbare Felder

| Bereich | Felder |
|---------|--------|
| **Allgemein** | **Servername**, **Server-Passwort**, **Maximale Spieler** (1 bis 64, Bots zählen mit), **Spielmodus**, **Startkarte**, **Region**, **Server-Tags** |
| **Runden und Wirtschaft** | **Maximale Runden**, **Rundenzeit**, **Rundenzeit auf Bombenkarten**, **Freezetime**, **Kaufzeit**, **Startgeld**, **Maximales Geld**, **C4-Timer**, **Aufwärmzeit**, **Seitenwechsel zur Halbzeit**, **Verlängerung**, **Zeitlimit pro Karte**, **Überall kaufen** (Expertenmodus) |
| **Teams und Bots** | **Eigenbeschuss**, **Teams automatisch ausgleichen**, **Inaktive und Teamkiller kicken**, **Beide Teams hören sich**, **Bots**, **Bot-Modus**, **Stärke der Bots**, **Maximaler Unterschied der Teamgröße** (Expertenmodus), **Kollision mit Teammitgliedern** (Expertenmodus), **Tote sprechen mit Lebenden** (Expertenmodus) |
| **Server und SourceTV** | **Steam-Server-Token**, **Ruhezustand ohne Spieler**, **Automatische Updates** sowie im Expertenmodus **Angezeigte Plätze**, **Dateiprüfung der Spieler**, **Cheats erlauben**, **SourceTV**, **SourceTV-Verzögerung**, **Demos aufnehmen**, **SourceTV-Port**, **RCON-Passwort** und **Zusätzliche Startparameter** |

Felder mit dem Zusatz (Expertenmodus) siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst.

> [!NOTE]
> Die Runden-, Team- und Bot-Regeln speichert der **Config-Editor** in der Regeldatei des aktiven Spielmodus, z.B. `gamemode_competitive_server.cfg`. Sie gelten deshalb nur für den Spielmodus, der beim Speichern eingestellt ist. Im Modus **Wingman** liest CS2 eine andere Regeldatei, dort wirken diese Felder nicht.

> [!TIP]
> Damit Dein Server im Serverbrowser öffentlich gelistet wird, brauchst Du einen **Steam-Server-Token** (App-ID 730). Du erstellst ihn kostenlos bei Steam unter „Spielserver verwalten“.

## server.cfg bearbeiten

Die `server.cfg` führt der Server bei jedem Kartenstart aus. Für Einstellungen, die es im **Config-Editor** nicht gibt, kannst Du sie selbst bearbeiten. Nach der Installation enthält sie nur einen Kommentar.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server oder nutze den **Datei-Browser** in der Verwaltung.

3. **server.cfg öffnen**\
   Öffne die Datei `server.cfg` unter:

   ```text
   /game/csgo/cfg/server.cfg
   ```

4. **Einstellungen anpassen**\
   Passe die gewünschten Werte an (siehe Tabelle unten).

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!WARNING]
> `hostname`, `sv_password`, `rcon_password` und `sv_setsteamaccount` setzt die Verwaltung beim Start aus den Feldern **Servername**, **Server-Passwort**, **RCON-Passwort** und **Steam-Server-Token**. Trage diese Werte nicht in die `server.cfg` ein, sondern ändere sie im **Config-Editor**.

### Wichtige Einstellungen

Diese Einstellungen in der `server.cfg` gelten für alle Spielmodi und werden von den Spielmodus-Configs nicht zurückgesetzt. Die meisten davon findest Du auch im **Config-Editor**:

| Einstellung | Beschreibung | Beispiel |
|-------------|-------------|----------|
| `sv_region` | Region im Serverbrowser (Feld **Region**) | `3` |
| `sv_tags` | Stichworte für die Suche im Serverbrowser (Feld **Server-Tags**) | `deutsch,retake` |
| `sv_alltalk` | Alle können sich hören, 0 = aus, 1 = an (Feld **Beide Teams hören sich**) | `0` |
| `sv_hibernate_when_empty` | Ruhezustand ohne Spieler, 0 = aus, 1 = an (Feld **Ruhezustand ohne Spieler**) | `1` |
| `sv_visiblemaxplayers` | Angezeigte Plätze im Serverbrowser, `-1` = wie **Maximale Spieler** (Feld **Angezeigte Plätze**) | `-1` |
| `tv_enable` | SourceTV, 0 = aus, 1 = an (Feld **SourceTV**) | `0` |

> [!TIP]
> **Beispiel**
>
> ```text
> sv_region 3
> sv_tags deutsch,retake
> sv_alltalk 0
> ```

## Spielmodus-Configs

Jeder Spielmodus hat eine eigene Config-Datei, die geladen wird, wenn der Modus ausgewählt wird:

| Datei | Spielmodus |
|-------|-----------|
| `gamemode_competitive.cfg` | Competitive |
| `gamemode_competitive2v2.cfg` | Wingman |
| `gamemode_casual.cfg` | Casual |
| `gamemode_deathmatch.cfg` | Deathmatch |
| `gamemode_custom.cfg` | Custom |
| `gamemode_armsrace.cfg` | Arms Race |
| `gamemode_demolition.cfg` | Demolition |

> [!NOTE]
> Die Spielmodus-Configs setzen Runden-Regeln wie `mp_maxrounds`, `mp_roundtime`, `mp_freezetime`, `mp_startmoney` oder `mp_friendlyfire` sowie die Bots bei jedem Kartenstart auf ihre Standardwerte. In der `server.cfg` wirken diese Einstellungen deshalb nicht. Direkt nach der Spielmodus-Config führt CS2 die Datei `gamemode_<Modus>_server.cfg` aus, z.B. `gamemode_competitive_server.cfg`. Dort hinein schreibt der **Config-Editor** die Felder der Bereiche **Runden und Wirtschaft** und **Teams und Bots**. Möchtest Du weitere Regeln ändern, ergänze sie in dieser Datei.

> [!TIP]
> **Beispiel für `gamemode_competitive_server.cfg`**
>
> ```text
> mp_maxrounds 24
> mp_roundtime_defuse 1.92
> mp_freezetime 15
> mp_buytime 20
> mp_startmoney 800
> mp_maxmoney 16000
> mp_friendlyfire 1
> ```

## Nützliche Konsolenbefehle

Du kannst folgende Befehle über die **Server-Konsole** in der Verwaltung ausführen:

| Befehl | Beschreibung |
|--------|-------------|
| `mp_warmup_end` | Aufwärmphase beenden |
| `mp_restartgame 1` | Spiel sofort neu starten |
| `changelevel de_dust2` | Map wechseln |
| `bot_kick` | Alle Bots entfernen |
| `bot_add_t` | Bot zu Terroristen hinzufügen |
| `bot_add_ct` | Bot zu Counter-Terroristen hinzufügen |
