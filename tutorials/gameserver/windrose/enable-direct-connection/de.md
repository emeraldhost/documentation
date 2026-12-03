---
slug: "direktverbindung-aktivieren"
language: "de"
title: "So aktivierst Du die Direktverbindung auf Deinem Windrose Server"
description: "Direktverbindung (UseDirectConnection) auf einem Windrose Server aktivieren"
tags: []
date: "2026-05-01"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["windrose"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Direktverbindung aktivieren"
sort: 2
related: ["gameserver/windrose/create-backup", "gameserver/windrose/download-savegame", "gameserver/windrose/join-server", "gameserver/windrose/set-invite-code"]
---

Mit der Option `UseDirectConnection` können sich Spieler direkt über die IP-Adresse und den Port mit Deinem Server verbinden, ohne den Invite Code zu verwenden. In der Verwaltung schaltest Du sie über den Schalter **Direktverbindung** ein.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den **Expertenmodus**. Erst dort siehst Du den Schalter **Direktverbindung**.

3. **Direktverbindung einschalten**\
   Schalte im Bereich **Verbindung** den Schalter **Direktverbindung** ein und speichere die Einstellung. Der **Config-Editor** schreibt den Wert als `UseDirectConnection` in die Datei `/R5/ServerDescription.json`.

4. **Server-Adresse eintragen**\
   Stoppe den Server, verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) und trage die IP-Adresse Deines Servers in der Datei `/R5/ServerDescription.json` im Eintrag `DirectConnectionServerAddress` ein:

   ```text
   "DirectConnectionServerAddress": "169.254.169.254",
   ```

   > [!NOTE]
   > `DirectConnectionServerPort` und `DirectConnectionProxyAddress` musst Du nicht anpassen. Die Verwaltung setzt bei jedem Start den Game Port Deines Servers als `DirectConnectionServerPort` und `0.0.0.0` als `DirectConnectionProxyAddress`. Änderungen an diesen Einträgen werden überschrieben.

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

## Per Direktverbindung beitreten

Sobald `UseDirectConnection` aktiviert ist, können Spieler Deinen Server direkt über die IP-Adresse erreichen.

1. **Windrose starten**\
   Starte Windrose.

2. **Spielen auswählen**\
   Klicke im Hauptmenü auf **Spielen**.

3. **Mit Server verbinden**\
   Wähle die Option **Mit Server verbinden** aus.

4. **IP-Adresse eingeben**\
   Trage die IP-Adresse und den Port Deines Servers im Format `IP:Port` ein und bestätige.

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > 169.254.169.254:7777
   > ```

> [!NOTE]
> Wenn `UseDirectConnection` aktiviert ist, können sich Spieler weiterhin über den Invite Code verbinden. Zusätzlich steht die Direktverbindung über IP-Adresse und Port zur Verfügung.
