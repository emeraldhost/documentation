---
slug: "pl3xmap-einrichten"
language: "de"
title: "So richtest Du Pl3xMap auf einem Minecraft Java Edition Server ein"
description: "Pl3xMap auf einem Minecraft Java Edition Server einrichten"
tags: []
date: "2026-04-17"
visibility: "public"
updated: "2026-08-20"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Pl3xMap einrichten"
sort: 3
related: ["gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap"]
---

Pl3xMap erstellt eine schlanke Web-Karte Deines Minecraft-Servers im Vanilla-Render-Stil. Die Karte kannst Du direkt im Browser öffnen.

> [!WARNING]
> Pl3xMap benötigt einen **eigenen Port** für den Webserver. Verwende **nicht** den Standard-Port Deines Servers!

> [!NOTE]
> Pl3xMap funktioniert nur mit **Paper**- oder **Purpur**-Servern. Auf Vanilla-, Spigot-, Forge- oder Fabric-Servern läuft es nicht.

## Schritt 1: Plugin installieren

1. **Plugin herunterladen**\
   Lade [Pl3xMap](https://modrinth.com/plugin/pl3xmap) für Deine Server-Version herunter und lege die `.jar`-Datei in den `plugins`-Ordner.

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

## Schritt 2: Port freischalten

1. **Netzwerk öffnen**\
   Öffne den Abschnitt **Netzwerk** in Deiner Verwaltung. Dort findest Du eine Übersicht aller verfügbaren Ports.

2. **Port auswählen**\
   Wähle einen freien Port aus und notiere ihn Dir.

> [!WARNING]
> Verwende **nicht** den Standard-Port Deines Servers! Pl3xMap benötigt einen separaten Port.

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Öffne die Datei `plugins/Pl3xMap/config.yml`.

2. **Port-Abschnitt suchen**\
   Suche nach dem Abschnitt `internal-webserver`:

   ```yaml
   settings:
     internal-webserver:
       enabled: true
       bind: 0.0.0.0
       port: 8080
   ```

3. **Port ersetzen**\
   Ersetze `8080` mit Deinem gewählten Port aus Schritt 2.

4. **Änderungen speichern**\
   Speichere die Datei.

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Karte aufrufen**\
   Öffne die Web-Karte im Browser unter:

   ```text
   http://DEINE_SERVER_IP:DEIN_PORT
   ```
