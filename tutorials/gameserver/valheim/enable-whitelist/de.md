---
slug: "whitelist-aktivieren"
language: "de"
title: "So aktivierst Du die Whitelist auf Deinem Valheim Server"
description: "Whitelist auf einem Valheim Server aktivieren"
tags: []
date: "2026-09-24"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Whitelist aktivieren"
sort: 17
related: ["gameserver/valheim/add-admin", "gameserver/valheim/kick-ban-players", "gameserver/valheim/join-server", "gameserver/valheim/enable-crossplay"]
---

Mit der Whitelist kannst Du den Zugang zu Deinem Server auf bestimmte Spieler beschränken. Valheim nutzt dafür die Datei `permittedlist.txt`. Am einfachsten bearbeitest Du die Whitelist auf der Seite **Spieler** Deiner Verwaltung.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

## Whitelist einrichten

> [!WARNING]
> Sobald auch nur **ein Spieler** auf der Whitelist steht, können nur noch eingetragene Spieler Deinem Server beitreten. Das gilt auch für Admins – trage Dich selbst und alle Admins ebenfalls ein. Eine leere Whitelist schränkt niemanden ein.

### Über die Seite Spieler

1. **Seite Spieler öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Spieler hinzufügen**\
   Klicke oben auf **Spieler hinzufügen** und trage im Feld **Spieler-ID** die SteamID64, den Steam-Profil-Link oder die ID aus der Spielerliste ein.

3. **Liste wählen**\
   Wähle unter **Wohin?** die Liste **Whitelist** und bestätige.

4. **Server neu starten**\
   Valheim liest die Liste nur beim Start. Starte Deinen Server neu, damit die Änderung gilt.

Wie die Seite im Detail funktioniert, erfährst Du unter [Spieler verwalten](/tutorials/gameserver/manage-players).

### Per SFTP

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **permittedlist.txt öffnen**\
   Öffne die Datei `permittedlist.txt` im Verzeichnis:

   ```text
   /.config/unity3d/IronGate/Valheim/permittedlist.txt
   ```

   Sie liegt im selben Ordner wie `adminlist.txt` und `bannedlist.txt`, eine Ebene über dem Ordner `worlds_local`. Der Server legt die Datei beim ersten Start automatisch an.

4. **Spieler eintragen**\
   Trage pro Zeile die Spieler-ID eines Spielers ein. Übernimm sie genau so, wie sie in der Spielerliste (`F2`) oder im Server-Log steht, inklusive Präfix sowie Groß- und Kleinschreibung (siehe [Spieler-ID herausfinden](#spieler-id-herausfinden)):

   ```text
   // List permitted players ID ONE per line
   Steam_76561198012345678
   Steam_76561198087654321
   ```

   Für Steam-Spieler funktioniert auch die reine SteamID64 ohne Präfix. Zeilen, die mit `//` beginnen, sind Kommentare und werden ignoriert. Spielernamen funktionieren in dieser Datei nicht, nur IDs. Achte darauf, dass vor und nach einer ID keine Leerzeichen stehen.

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!NOTE]
> Änderungen an der Whitelist gelten nach dem nächsten Neustart Deines Servers.

## Spieler-ID herausfinden

Die Spieler-ID hat das Format `[Plattform]_[ID]`. Bei Steam-Spielern ist das `Steam_` gefolgt von der SteamID64, z.B. `Steam_76561198012345678`. Du findest die ID auf zwei Wegen:

- In der Spielerliste im Spiel, die Du mit `F2` öffnest, während der Spieler auf dem Server ist.
- Im Server-Log, also in der Konsole Deiner Verwaltung, wenn der Spieler sich verbindet. Das gilt auch, wenn die Whitelist ihn abweist. Ohne Crossplay steht dort bei Steam-Spielern nur die SteamID64 ohne Präfix.

Crossplay-Spieler (z.B. von Xbox, PlayStation 5 oder Nintendo Switch 2) haben keine SteamID64. Für sie brauchst Du immer die ID aus der Spielerliste oder dem Server-Log.

> [!NOTE]
> Ob Dein Server Crossplay-Spieler überhaupt zulässt, stellst Du in der Anleitung [Crossplay aktivieren](/tutorials/gameserver/valheim/enable-crossplay) ein.

## Whitelist deaktivieren

Entferne alle Spieler von der Whitelist, entweder auf der Seite **Spieler** oder per SFTP in der `permittedlist.txt`. Kommentarzeilen mit `//` dürfen stehen bleiben. Nach dem nächsten Neustart können wieder alle Spieler beitreten, die nicht gebannt sind.
