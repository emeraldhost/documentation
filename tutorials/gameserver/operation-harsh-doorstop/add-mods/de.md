---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods auf Deinem Operation Harsh Doorstop Server hinzu"
description: "Mods auf einem Operation Harsh Doorstop Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["operation-harsh-doorstop"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 3
related: ["gameserver/operation-harsh-doorstop/add-admin", "gameserver/operation-harsh-doorstop/create-backup", "gameserver/operation-harsh-doorstop/join-server", "gameserver/operation-harsh-doorstop/kick-ban-players"]
---

Mods für Operation Harsh Doorstop stammen aus dem **Steam Workshop**. Auf dem Server landen sie als Ordner im Verzeichnis `Mods` – eine Mod-Liste oder Konfigurationsdatei, in der Du Mods aktivierst, gibt es nicht. Karten, Fraktionen und Spielmodi aus Mods wählst Du stattdessen über die Startkarte und die Kartenoptionen Deines Servers im **Config-Editor** aus.

> [!WARNING]
> Dein Server lädt Mods **nicht** selbstständig aus dem Workshop herunter. Du lädst den Mod-Ordner selbst herunter und überträgst ihn per SFTP auf den Server.

## Schritt 1: Mod herunterladen

1. **Mod im Workshop öffnen**\
   Öffne die gewünschte Mod im **Steam Workshop** von Operation Harsh Doorstop und abonniere sie. Steam legt die Mod anschließend lokal auf Deinem PC ab – im Steam-Verzeichnis unter `steamapps/workshop/content/736590/<Workshop-ID>`.

   > [!NOTE]
   > `736590` ist die Steam-App-ID von Operation Harsh Doorstop. Die Workshop-ID steht in der Adresszeile der Workshop-Seite hinter `?id=`.

2. **Alternative: Download per SteamCMD**\
   Du kannst die Mod auch ohne Abo mit SteamCMD auf Deinem PC herunterladen:

   ```text
   steamcmd +login anonymous +workshop_download_item 736590 <Workshop-ID> +quit
   ```

   Die Dateien liegen danach ebenfalls unter `steamapps/workshop/content/736590/<Workshop-ID>`.

3. **Mod-Ordner heraussuchen**\
   In diesem Verzeichnis findest Du den eigentlichen Mod-Ordner. Dieser Ordner – nicht der Ordner mit der Workshop-ID – wird später auf den Server kopiert. Wie er heißt, steht in der Regel in der Beschreibung der Mod.

## Schritt 2: Mod auf den Server hochladen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Mods-Ordner öffnen**\
   Wechsle in folgendes Verzeichnis. Der Ordner `Mods` wird bei der Installation Deines Servers angelegt:

   ```text
   /HarshDoorstop/Mods
   ```

4. **Mod-Ordner hochladen**\
   Lade den kompletten Mod-Ordner in dieses Verzeichnis hoch. Für jede Mod liegt dort genau ein Ordner:

   ```text
   /HarshDoorstop/Mods/MEINE_MOD
   ```

5. **Server starten**\
   Starte Deinen Server, sobald der Upload abgeschlossen ist.

> [!WARNING]
> Lade den Ordner vollständig hoch und starte den Server erst danach. Ein abgebrochener Upload führt dazu, dass Karten oder Spielmodi der Mod nicht geladen werden können.

## Schritt 3: Modinhalte auf dem Server aktivieren

Es reicht nicht, die Mod hochzuladen: Karten, Fraktionen und Spielmodi musst Du zusätzlich beim Start Deines Servers auswählen. Das machst Du in der **Verwaltung** im **Config-Editor** im Bereich **Karten**:

| Feld | Inhalt |
|------|--------|
| **Startkarte** | Die Karte, auf der der Server startet – bei einer Karten-Mod der Name der modifizierten Karte |
| **Zusätzliche Kartenoptionen** (Expertenmodus) | Optionen, die an die Startkarte angehängt werden. Jede Option beginnt mit `?`, Leerzeichen sind nicht erlaubt. |

In **Zusätzliche Kartenoptionen** sind zum Beispiel diese Optionen möglich:

| Option | Bedeutung |
|-----------|-----------|
| `?BluforFaction=` | Fraktion des blauen Teams |
| `?OpforFaction=` | Fraktion des roten Teams |
| `?game=` | Pfad der Spielmodus-Klasse aus einer Mod |

Ein Beispiel für einen modifizierten Server:

| Feld | Wert |
|------|------|
| **Startkarte** | `MODDED_MAP` |
| **Zusätzliche Kartenoptionen** | `?BluforFaction=MODDED_FACTION?OpforFaction=MODDED_FACTION?game=MODDED_GAMEMODE_PFAD` |

Das Feld **Zusätzliche Kartenoptionen** siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst. Speichere die Einstellungen und starte Deinen Server neu.

> [!NOTE]
> Die genauen Werte für Karten-, Fraktions- und Spielmodusnamen legt der Ersteller der Mod fest. Sie stehen in der Beschreibung der Mod im Workshop – erfundene oder falsch geschriebene Namen führen dazu, dass der Server nicht wie erwartet startet. Lässt Du `?game=` weg, verwendet der Server den Standard-Spielmodus der Karte.

> [!TIP]
> Mods, die nur Inhalte ergänzen (zum Beispiel zusätzliche Ausrüstung), benötigen oft keine Kartenoptionen. Nur Karten, Fraktionen und Spielmodi müssen ausdrücklich ausgewählt werden.

## Was Spieler tun müssen

Karten, Fraktionen und Spielmodi aus Mods müssen auch auf den PCs Deiner Mitspieler vorliegen. Am zuverlässigsten ist es, wenn alle die verwendeten Mods im **Steam Workshop** abonnieren und das Spiel anschließend neu starten.

## Mod entfernen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Config-Editor bereinigen**\
   Entferne im **Config-Editor** alle Verweise auf die Mod aus den Feldern **Startkarte** und **Zusätzliche Kartenoptionen** – also modifizierte Karte, Fraktionen und Spielmodus. Prüfe auch die **Kartenrotation**. Bleibt ein Verweis stehen, startet der Server anschließend nicht mehr korrekt.

3. **Ordner löschen**\
   Lösche den Mod-Ordner per SFTP aus `/HarshDoorstop/Mods`.

4. **Server starten**\
   Starte Deinen Server.
