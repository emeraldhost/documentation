---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Counter-Strike Source Server"
description: "Spieler auf einem Counter-Strike Source Server kicken und bannen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-source"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 5
related: ["gameserver/counter-strike-source/add-admin", "gameserver/counter-strike-source/add-mods", "gameserver/counter-strike-source/create-backup", "gameserver/counter-strike-source/join-server"]
---

Spieler entfernst Du entweder über die **Serverkonsole** in der Verwaltung oder – falls SourceMod installiert ist – direkt im Spiel über die **SourceMod-Befehle**.

## Spieler anzeigen

1. **Serverkonsole öffnen**\
   Öffne die Konsole Deines Servers über die Verwaltung.

2. **Spielerliste abrufen**\
   Gib folgenden Befehl ein:

   ```text
   status
   ```

   Die Ausgabe zeigt Dir für jeden verbundenen Spieler die **userid** und die **SteamID**. Diese Werte brauchst Du für die folgenden Befehle.

## Befehle über die Serverkonsole

| Befehl | Beschreibung |
|--------|-------------|
| `status` | Server- und Spielerinformationen inklusive userid und SteamID anzeigen |
| `kick <Spielername>` | Spieler über den Spielernamen vom Server entfernen |
| `kickid <userid\|SteamID> [Grund]` | Spieler über die ID vom Server entfernen |
| `banid <Minuten> <SteamID> [kick]` | Spieler bannen (`0` = dauerhaft) |
| `removeid <SteamID>` | Bann einer SteamID aufheben |
| `removeip <IP>` | Bann einer IP-Adresse aufheben |
| `writeid` | Dauerhafte SteamID-Banns in `banned_user.cfg` speichern |
| `writeip` | Dauerhafte IP-Banns in `banned_ip.cfg` speichern |
| `changelevel <Mapname>` | Map wechseln |

### Spieler kicken

```text
kick <Spielername>
```

Statt des Namens kannst Du auch die userid oder die SteamID angeben:

```text
kickid STEAM_0:1:12345678 Grund
```

Ein gekickter Spieler wird vom Server entfernt, kann aber sofort wieder beitreten.

### Spieler bannen

```text
banid 60 STEAM_0:1:12345678 kick
```

Die Dauer steht in Minuten vor der SteamID, `0` bannt dauerhaft. Der Zusatz `kick` entfernt den Spieler sofort vom Server – ohne ihn wirkt der Bann erst beim nächsten Verbindungsversuch.

### Banns dauerhaft speichern

> [!IMPORTANT]
> Banns liegen zunächst nur im Arbeitsspeicher des Servers und sind nach einem Neustart wieder verschwunden. Speichere sie deshalb nach jeder Änderung mit `writeid` (SteamID-Banns) beziehungsweise `writeip` (IP-Banns). Die Banns werden dann in die Dateien `/cstrike/cfg/banned_user.cfg` und `/cstrike/cfg/banned_ip.cfg` geschrieben.

> [!NOTE]
> In die Dateien geschrieben werden ausschließlich dauerhafte Banns, also Einträge mit der Dauer `0`. Zeitlich begrenzte Banns bleiben nur bis zum nächsten Neustart bestehen. Wer dauerhaft gesperrt bleiben soll, wird deshalb mit `banid 0 <SteamID> kick` gebannt.

> [!NOTE]
> Damit gespeicherte Banns nach einem Neustart wieder gelten, müssen die Dateien beim Serverstart ausgeführt werden. Trage dafür per [SFTP](/tutorials/gameserver/establish-sftp-connection) in `/cstrike/cfg/server.cfg` folgende Zeilen ein. Fehlt die Datei noch, speichere zuerst eine beliebige Einstellung im **Config-Editor**, dann legt die Verwaltung sie an:
>
> ```text
> exec banned_ip.cfg
> exec banned_user.cfg
> ```

## RCON aktivieren

Über RCON führst Du dieselben Befehle auch von außerhalb der Verwaltung aus.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Passwort setzen**\
   Trage im Feld **RCON-Passwort** ein sicheres Passwort ein. Leerzeichen, Anführungszeichen und Semikolons sind nicht erlaubt. Lässt Du das Feld leer, ist RCON ausgeschaltet.

4. **Speichern und neu starten**\
   Speichere die Einstellung und starte Deinen Server neu. Der Config-Editor schreibt das Passwort als `rcon_password` in die Datei `/cstrike/cfg/server.cfg`.

> [!NOTE]
> RCON läuft über denselben Port wie das Spiel – einen eigenen RCON-Port gibt es nicht. Befehle setzt Du anschließend über `rcon <Befehl>` ab.

> [!IMPORTANT]
> Wer Dein RCON-Passwort kennt, hat die volle Kontrolle über Deinen Server. Gib es nicht weiter und nutze ein eigenes, langes Passwort.

> [!TIP]
> Du kannst RCON zusätzlich gegen Passwort-Rateversuche absichern. Trage dafür in der `server.cfg` folgende Zeilen ein:
>
> ```text
> sv_rcon_maxfailures 5
> sv_rcon_banpenalty 1440
> ```
>
> Werden mehr als fünf Anmeldeversuche mit falschem Passwort gezählt, sperrt der Server die betreffende IP-Adresse für 1440 Minuten (24 Stunden).

## Befehle über SourceMod

Ist SourceMod installiert, kannst Du Spieler direkt aus dem Spiel heraus verwalten. Wie Du SourceMod einrichtest und Dir Adminrechte gibst, steht unter [Mods hinzufügen](/tutorials/gameserver/counter-strike-source/add-mods) und [Admin hinzufügen](/tutorials/gameserver/counter-strike-source/add-admin).

| Befehl | Syntax | Benötigtes Flag |
|--------|--------|-----------------|
| `sm_kick` | `<#userid\|Name> [Grund]` | `c` (kick) |
| `sm_ban` | `<#userid\|Name> <Minuten\|0> [Grund]` | `d` (ban) |
| `sm_banip` | `<IP\|#userid\|Name> <Dauer> [Grund]` | `d` (ban) |
| `sm_addban` | `<Dauer> <SteamID> [Grund]` | `m` (rcon) |
| `sm_unban` | `<SteamID\|IP>` | `e` (unban) |
| `sm_who` | `[#userid\|Name]` | `b` (generic) |
| `sm_map` | `<Map>` | `g` (changemap) |
| `sm_rcon` | `<Befehl>` | `m` (rcon) |

> [!NOTE]
> Bei `sm_ban` und `sm_banip` bedeutet die Dauer `0` einen dauerhaften Bann. Mit `sm_addban` kannst Du auch Spieler bannen, die gerade nicht auf dem Server sind. Alle Befehle funktionieren sowohl in der Spielkonsole als auch im Chat – dort schreibst Du statt `sm_kick` einfach `!kick` oder `/kick`.

### Beispiele

```text
sm_kick "Spielername" Regelverstoß
```

```text
sm_ban #12 60 Regelverstoß
```

```text
sm_addban 0 STEAM_0:1:12345678 Regelverstoß
```

## Bann aufheben

Über die Serverkonsole:

```text
removeid STEAM_0:1:12345678
```

```text
removeip 169.254.169.254
```

Führe anschließend erneut `writeid` beziehungsweise `writeip` aus, damit die Änderung dauerhaft gespeichert wird.

Mit SourceMod:

```text
sm_unban STEAM_0:1:12345678
```

```text
sm_unban 169.254.169.254
```

> [!NOTE]
> Alternativ stoppst Du Deinen Server und löschst die betreffende Zeile per [SFTP](/tutorials/gameserver/establish-sftp-connection) aus `/cstrike/cfg/banned_user.cfg` beziehungsweise `/cstrike/cfg/banned_ip.cfg`.
