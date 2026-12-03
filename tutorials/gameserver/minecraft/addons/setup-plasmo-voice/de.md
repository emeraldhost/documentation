---
slug: "plasmo-voice-einrichten"
language: "de"
title: "So richtest Du Plasmo Voice auf einem Minecraft Java Edition Server ein"
description: "Plasmo Voice auf einem Minecraft Java Edition Server einrichten"
tags: []
date: "2026-04-17"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Plasmo Voice einrichten"
sort: 5
related: ["gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-pl3xmap", "gameserver/minecraft/addons/setup-simple-voice-chat"]
---

Plasmo Voice bringt Proximity Voice Chat auf Deinen Minecraft Server. Es ähnelt Simple Voice Chat, bietet aber zusätzliche Features wie Gruppen und Radios.

> [!NOTE]
> Plasmo Voice nutzt für den Voice Chat einen UDP-Port. Wir empfehlen dafür einen Port aus **Frei nutzbare Ports** statt des **Spiel-Ports**.

> [!NOTE]
> Alle Spieler, die Voice Chat nutzen möchten, müssen den [Plasmo Voice Mod](https://modrinth.com/mod/plasmo-voice) ebenfalls installiert haben.

## Schritt 1: Mod oder Plugin installieren

1. **Plasmo Voice herunterladen**\
   Lade [Plasmo Voice](https://modrinth.com/plugin/plasmo-voice) für Deine Server-Version herunter.
   - Für **Fabric/Forge/NeoForge**: Lade die Mod-Version herunter und lege sie in den `mods`-Ordner.
   - Für **Paper/Folia**: Lade die Plugin-Version herunter und lege sie in den `plugins`-Ordner.

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

> [!TIP]
> Statt die Datei selbst hochzuladen, kannst Du Plasmo Voice auch in der Verwaltung über die Seite **Plugins & Mods** suchen und installieren. Wie das geht, erfährst Du in [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins) und [Mods installieren](/tutorials/gameserver/minecraft/install-mods).

## Schritt 2: Freien Port nachsehen

1. **Netzwerk öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Netzwerk**.

2. **Freien Port auswählen**\
   Im Abschnitt **Frei nutzbare Ports** stehen die Zusatzports, die Dein Server für eigene Dienste wie Plasmo Voice hat, egal ob TCP oder UDP. Eine Firewall-Freischaltung ist nicht erforderlich. Wähle einen dieser Ports aus und notiere ihn Dir.

   ![Seite „Netzwerk“ mit den Abschnitten „Spiel-Ports“ und „Frei nutzbare Ports“, die Kachel mit 169.254.169.254:25570 ist markiert](images/01-freier-port.webp)

> [!WARNING]
> Verwende **nicht** den **Spiel-Port** oder einen Port aus **Spiel-Ports**. Diese Ports verwendet Dein Spiel automatisch.

> [!NOTE]
> Für die Seite **Netzwerk** brauchst Du im Team das Recht **Netzwerk ansehen**. Fehlt der Abschnitt **Frei nutzbare Ports**, hat Dein Server keinen freien Zusatzport. Lass in diesem Fall in Schritt 3 `port = 0` stehen, dann nutzt Plasmo Voice den **Spiel-Port** mit.

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Öffne die Verwaltung Deines Servers, klicke in der linken Seitenleiste auf **Datei-Browser** und navigiere zur Config-Datei von Plasmo Voice.
   - **Fabric/Forge/NeoForge**: `config/plasmovoice/config.toml`
   - **Paper/Folia**: `plugins/PlasmoVoice/config.toml`

2. **Port-Zeile suchen**\
   Öffne die Datei und suche nach der Zeile:

   ```text
   port = 0
   ```

3. **Port ersetzen**\
   Ersetze `0` mit Deinem gewählten Port aus Schritt 2.

   ```text
   port = DEIN_PORT
   ```

4. **Änderungen speichern**\
   Speichere die Datei.

   ![Dialog „Datei bearbeiten“ mit der config.toml von Plasmo Voice und der Zeile port = 25570, der Button „Speichern“ ist markiert](images/02-plasmovoice-config.webp)

> [!TIP]
> Der Standardwert `0` bedeutet, dass Plasmo Voice den **Spiel-Port** Deines Servers verwendet. Um Konflikte zu vermeiden, empfehlen wir einen dedizierten Port.

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Konsole prüfen**\
   Überprüfe in der Server-Konsole, ob Plasmo Voice erfolgreich gestartet wurde.
