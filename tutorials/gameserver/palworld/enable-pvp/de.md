---
slug: "pvp-aktivieren"
language: "de"
title: "So aktivierst Du PvP auf Deinem Palworld Server"
description: "PvP auf einem Palworld Server aktivieren"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "PvP aktivieren"
sort: 20
related: ["gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-raids", "gameserver/palworld/add-mods"]
---

Du kannst den PvP-Modus aktivieren, damit Spieler gegeneinander kämpfen können. Dafür schaltest Du zwei Einstellungen gemeinsam ein: **PvP** und **Spieler können Spieler verletzen**.

## PvP im Config-Editor aktivieren

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Gameplay**. Dort findest Du die Einstellungen **PvP** und **Spieler können Spieler verletzen**. Alternativ suchst Du oben im Suchfeld nach „PvP“, im **Expertenmodus** auch nach dem Schlüssel `bIsPvP`.

3. **Werte ändern**\
   Schalte **PvP** und **Spieler können Spieler verletzen** ein. Beide sind standardmäßig aus. Erst mit beiden Einstellungen können Spieler sich gegenseitig Schaden zufügen. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## PvP per SFTP aktivieren

> [!WARNING]
> Stelle sicher, dass Dein Server gestoppt ist, bevor Du die Config-Datei bearbeitest. Änderungen an der `PalWorldSettings.ini` werden sonst vom Spiel überschrieben.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Config-Datei öffnen**\
   Öffne die Datei `PalWorldSettings.ini` unter:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **PvP aktivieren**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   bIsPvP=True
   bEnablePlayerToPlayerDamage=True
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

## Weitere PvP-Einstellungen

| Einstellung im Config-Editor | Eintrag in der Datei | Standard | Beschreibung |
|------------------------------|----------------------|----------|-------------|
| **Spieler können Spieler verletzen** (Kategorie **Gameplay**) | `bEnablePlayerToPlayerDamage` | `False` | Spieler können sich gegenseitig Schaden zufügen |
| **Eigenbeschuss** (Kategorie **Gameplay**) | `bEnableFriendlyFire` | `False` | Gilden-Mitglieder können sich gegenseitig Schaden zufügen |
| **Fremde Todesbeute aufheben** (Kategorie **Spieler und Gilden**) | `bCanPickupOtherGuildDeathPenaltyDrop` | `False` | Spieler dürfen die Todes-Drops von Spielern anderer Gilden aufheben |
