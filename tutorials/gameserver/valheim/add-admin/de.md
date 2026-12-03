---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Valheim Server hinzu"
description: "Admin auf einem Valheim Server hinzufügen"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/valheim/download-savegame", "gameserver/valheim/install-bepinex", "gameserver/valheim/add-mods", "gameserver/valheim/add-savegame"]
---

Admins dürfen auf Deinem Valheim Server im Spiel Befehle wie `kick` und `ban` nutzen. Der Server speichert sie in der Datei `adminlist.txt`, jeder Admin wird anhand seiner Spieler-ID erkannt. Am einfachsten trägst Du Admins auf der Seite **Spieler** Deiner Verwaltung ein.

## Spieler-ID herausfinden

Die Spieler-ID hat das Format `[Plattform]_[ID]`. Bei Steam-Spielern ist das `Steam_` gefolgt von der [SteamID64](/tutorials/gameserver/steamid64-find-out), also der 17-stelligen Zahl in ihrem Steam-Profil-Link, z.B. `Steam_76561198012345678`. Du findest die ID auf zwei Wegen:

- In der Spielerliste im Spiel, die Du mit `F2` öffnest, während der Spieler auf dem Server ist.
- Im Server-Log, also in der Konsole Deiner Verwaltung, wenn der Spieler sich verbindet. Ohne Crossplay steht dort bei Steam-Spielern nur die SteamID64 ohne Präfix.

Crossplay-Spieler von Xbox, PlayStation 5 oder Nintendo Switch 2 haben keine SteamID64. Für sie brauchst Du immer die ID aus der Spielerliste oder dem Server-Log.

## Admin über die Seite Spieler eintragen

1. **Seite Spieler öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Spieler hinzufügen**\
   Klicke oben auf **Spieler hinzufügen** und trage im Feld **Spieler-ID** die SteamID64, den Steam-Profil-Link oder die ID aus der Spielerliste ein.

3. **Liste wählen**\
   Wähle unter **Wohin?** die Liste **Admins** und bestätige.

4. **Server neu starten**\
   Valheim liest die Liste nur beim Start. Starte Deinen Server neu, damit der neue Admin seine Rechte erhält.

Wie die Seite im Detail funktioniert, erfährst Du unter [Spieler verwalten](/tutorials/gameserver/manage-players).

## Admin per SFTP eintragen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **adminlist.txt öffnen**\
   Öffne die Datei `adminlist.txt` im Verzeichnis:

   ```text
   /.config/unity3d/IronGate/Valheim/adminlist.txt
   ```

   Der Server legt die Datei beim ersten Start automatisch an.

4. **Spieler-ID eintragen**\
   Trage die Spieler-ID des Spielers ein, der Admin werden soll. Füge pro Zeile eine ID hinzu und übernimm sie genau so, wie sie in der Spielerliste (`F2`) oder im Server-Log steht, inklusive Präfix sowie Groß- und Kleinschreibung:

   ```text
   Steam_76561198012345678
   Steam_76561198087654321
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!NOTE]
> Für Steam-Spieler funktioniert auch die reine [SteamID64](/tutorials/gameserver/steamid64-find-out) ohne Präfix. Zeilen, die mit `//` beginnen, sind Kommentare und werden ignoriert.

> [!NOTE]
> Änderungen an der Adminliste gelten nach dem nächsten Neustart Deines Servers.
