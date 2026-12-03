---
slug: "savegame-herunterladen"
language: "de"
title: "So lädst Du das Savegame Deines Terraria Servers herunter"
description: "Savegame von einem Terraria Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["terraria"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame herunterladen"
sort: 2
related: ["gameserver/terraria/add-savegame", "gameserver/terraria/create-backup", "gameserver/terraria/join-server", "gameserver/terraria/kick-ban-players"]
---

Du kannst die Welt Deines Servers jederzeit auf Deinen PC herunterladen – zum Beispiel als zusätzliche Sicherung, zum Archivieren oder um sie auf einen anderen Server zu übertragen.

## Welt in der Verwaltung herunterladen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Herunterladen wählen**\
   Wähle im Menü (**…**) der gewünschten Welt **Herunterladen**. Die Welt mit dem Status **Aktiv** ist die, die Dein Server lädt.

3. **Herunterladen**\
   Folge den Schritten im Dialog. Läuft Dein Server, zeigt Dir der Dialog, ob die Verwaltung ihn für eine vollständige Kopie kurz stoppt oder ob im Download der Stand der letzten Speicherung steckt.

Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

## Welt per SFTP herunterladen

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Datei herunterlädst. Während der Server läuft, speichert er in regelmäßigen Abständen – Du würdest sonst eine unvollständige oder beschädigte Welt herunterladen.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis:

   ```text
   /saves/Worlds/
   ```

4. **Welt herunterladen**\
   Lade die `.wld`-Datei Deiner Welt auf Deinen PC herunter. Die komplette Welt steckt in dieser einen Datei.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!TIP]
> **Welche Datei ist die richtige?**\
> Welche Welt geladen wird, erkennst Du am Feld **Weltname** in der Kategorie **Welt** im **Config-Editor** der Verwaltung. Steht dort z.B. `MeineWelt`, benötigst Du die Datei `MeineWelt.wld`.

> [!NOTE]
> **Sicherungsdateien**\
> Der Server legt zusätzlich Sicherungen mit der Endung `.bak` im selben Ordner ab. Sie gehören zu Deiner Welt und enthalten einen etwas älteren Stand. Lade sie bei Bedarf mit herunter, wenn Du eine vollständige Kopie Deines Weltordners haben möchtest.

> [!TIP]
> **Welt lokal weiterspielen**\
> Kopiere die heruntergeladene `.wld`-Datei auf Deinem PC nach `%userprofile%\Documents\My Games\Terraria\Worlds`, um die Welt im Einzelspieler zu öffnen.

> [!TIP]
> **Welt wieder einspielen**\
> Möchtest Du die Welt später wieder auf einen Server übertragen, folge der Anleitung [Savegame hinzufügen](/tutorials/gameserver/terraria/add-savegame).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/terraria/create-backup).
