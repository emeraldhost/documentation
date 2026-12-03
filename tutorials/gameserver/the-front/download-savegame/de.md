---
slug: "savegame-herunterladen"
language: "de"
title: "So lädst Du das Savegame Deines The Front Servers herunter"
description: "Savegame von einem The Front Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-front"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame herunterladen"
sort: 3
related: ["gameserver/the-front/add-savegame", "gameserver/the-front/create-backup", "gameserver/the-front/join-server", "gameserver/the-front/kick-ban-players"]
---

Der Spielstand eines The Front Servers ist keine einzelne Datei, sondern der komplette Ordner `GameStates`. Darin liegen die Welt, alle Bauwerke, die Spielerdaten und die Gildendaten.

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Dateien herunterlädst. The Front speichert im laufenden Betrieb regelmäßig – lädst Du währenddessen herunter, kann der Spielstand unvollständig sein.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis:

   ```text
   /TheFrontManager/<Spielstand>/Saved/
   ```

   > [!NOTE]
   > **Welcher Ordner?**\
   > Der Ordner trägt den Namen, der in der Verwaltung im **Config-Editor** im Bereich **Gameplay** im Feld **Spielstand** steht (Standard: `new`).

4. **GameStates herunterladen**\
   Lade den kompletten Ordner `GameStates` mit allen Unterordnern und Dateien auf Deinen PC herunter.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!WARNING]
> Ein Spielstand ist immer der vollständige Ordner `GameStates`. Lade ihn stets komplett herunter – einzelne Dateien daraus ergeben keinen nutzbaren Spielstand.

> [!NOTE]
> **Was steckt im Ordner GameStates?**
>
> | Eintrag | Inhalt |
> |---------|--------|
> | `Worlds/` | Die Welt Deines Servers |
> | `Players/` | Die Spielerdaten |
> | `DeletedPlayers/` | Gelöschte Spielerdaten |
> | `Accounts/Accounts.csv` | Die Accounts auf Deinem Server |
> | `Accounts/NickNames.csv` | Die vergebenen Spielernamen |
> | `Accounts/GM.csv` | Admins und Banns |
> | `ConstructData.sav` | Alle gebauten Objekte |
> | `GuildData.sav` | Die Gilden auf Deinem Server |

> [!TIP]
> **Servereinstellungen**\
> Deine Servereinstellungen liegen nicht in einer Datei auf dem Server. Die Verwaltung übergibt sie bei jedem Start aus dem **Config-Editor** als Startparameter. Notiere sie Dir bei Bedarf dort.

> [!TIP]
> **Spielstand wieder einspielen**\
> Möchtest Du den Spielstand später wieder auf einen Server übertragen, folge der Anleitung [Savegame hinzufügen](/tutorials/gameserver/the-front/add-savegame).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/the-front/create-backup).
