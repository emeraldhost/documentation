---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem GTA San Andreas Server hinzu"
description: "Admin auf einem GTA San Andreas Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["gta-samp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/gta-samp/add-mods", "gameserver/gta-samp/create-backup", "gameserver/gta-samp/join-server", "gameserver/gta-samp/kick-ban-players"]
---

SA-MP hat **kein Adminsystem mit Spieler-IDs**. Es gibt keine Admin-Datei, in die Du eine ID einträgst, und kein Rechtesystem mit mehreren Stufen. Die einzige eingebaute Administrationsfunktion ist **RCON** – wer das RCON-Passwort kennt, ist Admin.

> [!NOTE]
> Abgestufte Adminrechte, Login über einen Account oder Befehle wie `/setadmin` kommen immer vom **Gamemode**, nicht vom Server. Wie Du dort Admins einträgst, steht in der Dokumentation des jeweiligen Gamemodes.

## RCON-Passwort setzen

Das RCON-Passwort schreibt die Verwaltung bei jedem Start in die `server.cfg` (Eintrag `rcon_password`). Änderst Du es direkt in der Datei, wird es beim nächsten Start wieder überschrieben. Du änderst es deshalb im **Config-Editor**.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Expertenmodus öffnen**\
   Wechsle in den **Expertenmodus**. Erst dort siehst Du im Bereich **Server** das Feld **RCON-Passwort**.

3. **Passwort eintragen**\
   Trage im Feld **RCON-Passwort** ein eigenes Passwort ein. Es darf höchstens 32 Zeichen lang sein und keine Leerzeichen enthalten.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!IMPORTANT]
> Mit dem Wert `changeme` startet der SA-MP-Server nicht. Bei der Installation setzt die Verwaltung deshalb bereits ein Passwort ein. Vergib trotzdem ein eigenes, sicheres Passwort.

> [!WARNING]
> Das RCON-Passwort ist nicht das Serverpasswort. Mit dem RCON-Passwort erhält jeder die volle Kontrolle über Deinen Server – gib es nur an Personen weiter, denen Du vertraust, und verwende ein anderes Passwort als das Beitrittspasswort Deines Servers.

## Im Spiel als Admin anmelden

1. **Server beitreten**\
   Verbinde Dich wie gewohnt mit Deinem Server. Siehe [Server beitreten](/tutorials/gameserver/gta-samp/join-server).

2. **Chat öffnen**\
   Drücke `T`, um den Chat zu öffnen.

3. **Anmelden**\
   Melde Dich mit Deinem RCON-Passwort an:

   ```text
   /rcon login dein-sicheres-passwort
   ```

4. **Befehle nutzen**\
   Nach der Anmeldung führst Du RCON-Befehle mit vorangestelltem `/rcon` aus:

   ```text
   /rcon players
   ```

## Nützliche RCON-Befehle

| Befehl | Beschreibung |
|--------|--------------|
| `/rcon players` | Zeigt alle verbundenen Spieler mit ID, Name, IP-Adresse und Ping |
| `/rcon say <Text>` | Sendet eine Nachricht an alle Spieler |
| `/rcon hostname <Name>` | Ändert den angezeigten Servernamen |
| `/rcon password <Passwort>` | Setzt ein Beitrittspasswort – `password 0` entfernt es wieder |
| `/rcon mapname <Name>` | Ändert den im Serverbrowser angezeigten Kartennamen |
| `/rcon gmx` | Startet den Gamemode neu und lädt dabei den nächsten Eintrag aus Deiner Gamemode-Liste |
| `/rcon changemode <Gamemode>` | Wechselt den Gamemode |
| `/rcon weather <ID>` | Ändert das Wetter |
| `/rcon gravity <Wert>` | Ändert die Schwerkraft |
| `/rcon exit` | Fährt den Server herunter |

> [!TIP]
> Wie Du Spieler mit RCON vom Server entfernst, erfährst Du unter [Spieler kicken & bannen](/tutorials/gameserver/gta-samp/kick-ban-players).

## Externe Remote Console

Neben dem Weg über den Chat gibt es die externe Remote Console. Damit setzt Du RCON-Befehle ab, ohne im Spiel zu sein – die Befehle werden dort **ohne** das Präfix `/rcon` eingegeben.

Ob dieser externe Zugang aktiv ist, steuert der folgende Eintrag in der `server.cfg`, die Du per [SFTP](/tutorials/gameserver/establish-sftp-connection) oder im **Config-Editor** im **Expertenmodus** bearbeitest:

```text
rcon 1
```

Der Server liest den Eintrag nur beim Start. Starte Deinen Server nach einer Änderung neu.

> [!WARNING]
> Ein aktivierter externer RCON-Zugang ist aus dem Internet erreichbar. Nutze ihn nur mit einem starken Passwort und schalte ihn ab, wenn Du ihn nicht brauchst.
