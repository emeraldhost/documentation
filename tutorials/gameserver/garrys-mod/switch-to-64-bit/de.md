---
slug: "auf-64-bit-umstellen"
language: "de"
title: "So stellst Du Deinen Garry's Mod Server auf 64 Bit um"
description: "Einen Garry's Mod Server im Config-Editor von 32 Bit auf 64 Bit umstellen"
tags: []
date: "2026-12-27"
visibility: "public"
updated: "2026-12-27"
cta: "gameserver"
product_keys: ["garrys-mod"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Auf 64 Bit umstellen"
sort: 17
related: ["gameserver/garrys-mod/configure-server", "gameserver/garrys-mod/create-backup", "gameserver/garrys-mod/install-darkrp", "gameserver/garrys-mod/change-tickrate"]
---
Dein Garry's Mod Server läuft standardmäßig mit der 32-Bit-Version. Auf Wunsch stellst Du ihn im **Config-Editor** auf 64 Bit um. Die 64-Bit-Version kann mehr Arbeitsspeicher nutzen, das hilft z.B. bei Servern mit vielen Addons.

## Voraussetzungen

- Du hast ein aktuelles Backup Deines Servers, siehe [Backup erstellen](/tutorials/gameserver/garrys-mod/create-backup).
- Nutzt Du eigene Module im Ordner `/garrysmod/lua/bin/`, z.B. MySQLOO, brauchst Du sie in der 64-Bit-Variante, siehe [Eigene Module austauschen](#eigene-module).

## Auf 64 Bit umstellen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **64 Bit auswählen**\
   Klicke links unter **Einstellungen** auf die Kategorie **Server** und wähle bei **Version (32 oder 64 Bit)** den Eintrag **64 Bit**. Lass **Automatische Updates** eingeschaltet, damit der Server die neue Version beim nächsten Start lädt.

   ![Config-Editor, Karte „Server“: bei der Einstellung „Version (32 oder 64 Bit)“ ist „64 Bit“ ausgewählt und markiert (1)](images/01-64-bit-auswaehlen.webp)

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**. Ist Dein Server gestoppt, starte ihn anschließend.

Beim Start lädt Dein Server die 64-Bit-Version herunter. Dieser Start dauert deshalb länger als sonst.

<a name="eigene-module"></a>

## Eigene Module austauschen

Module im Ordner `/garrysmod/lua/bin/` müssen zur Version Deines Servers passen. Ob ein Modul passt, erkennst Du am Ende des Dateinamens:

| Version | Ende des Dateinamens | Beispiel |
| ------- | -------------------- | -------- |
| 32 Bit | `_linux.dll` | `gmsv_mysqloo_linux.dll` |
| 64 Bit | `_linux64.dll` | `gmsv_mysqloo_linux64.dll` |

Lade die 64-Bit-Variante von der Seite des Modul-Entwicklers herunter und lade sie per [SFTP](/tutorials/gameserver/establish-sftp-connection) in denselben Ordner hoch. Gibt es für ein Modul keine 64-Bit-Variante, bleib bei 32 Bit. Normale Addons aus dem Workshop, die nur aus Lua-Dateien, Modellen oder Karten bestehen, musst Du nicht austauschen.

## Prüfen, welche Version läuft

Gib in der Konsole in der Verwaltung Deines Servers folgenden Befehl ein, während der Server läuft:

```text
lua_run print(jit.os, jit.arch)
```

Steht in der Ausgabe `x64`, läuft Dein Server mit 64 Bit. Bei `x86` läuft er mit 32 Bit.

> [!NOTE]
> Steht dort nach dem Neustart weiterhin `x86`, prüfe im **Config-Editor**, ob **Automatische Updates** eingeschaltet ist. Warte dann mindestens fünf Minuten und starte Deinen Server noch einmal neu: Startest Du ihn mehrmals kurz hintereinander, lädt er nicht jedes Mal ein Update.

## Zurück auf 32 Bit

Wähle bei **Version (32 oder 64 Bit)** wieder **32 Bit**, speichere und starte Deinen Server neu. Für eigene Module brauchst Du dann wieder die Dateien, die auf `_linux.dll` enden.
