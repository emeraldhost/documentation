---
slug: "bluemap-einrichten"
language: "de"
title: "So richtest Du BlueMap auf einem Minecraft Java Edition Server ein"
description: "BlueMap auf einem Minecraft Java Edition Server einrichten"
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
short_title: "BlueMap einrichten"
sort: 1
related: ["gameserver/minecraft/use-tp-command", "gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-plasmo-voice"]
---

BlueMap erstellt eine 3D-Web-Karte Deines Minecraft-Servers, die Du im Browser anzeigen kannst. Die Karte wird als Mesh mit Texturen gerendert und erlaubt Kamerafahrten durch die Welt.

> [!WARNING]
> BlueMap benötigt einen **eigenen Port** für den Webserver. Verwende **nicht** den Standard-Port Deines Servers!

## Schritt 1: Mod oder Plugin installieren

1. **Mod oder Plugin herunterladen**\
   Lade [BlueMap](https://modrinth.com/plugin/bluemap) für Deine Server-Version herunter.
   - Für **Fabric/Forge**: Lade die Mod-Version herunter und lege sie in den `mods`-Ordner.
   - Für **Paper/Spigot/Bukkit**: Lade die Plugin-Version herunter und lege sie in den `plugins`-Ordner.

   Alternativ suchst Du BlueMap in der Verwaltung Deines Servers auf der Seite **Plugins & Mods** und installierst es dort direkt (siehe [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins) und [Mods hinzufügen](/tutorials/gameserver/minecraft/install-mods)).

   ![Seite „Plugins“ mit der Suche nach BlueMap (1) und dem Button „Installieren“ des Treffers BlueMap (2)](images/01-bluemap-suchen.webp)

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

## Schritt 2: Freien Port auswählen

1. **Netzwerk öffnen**\
   Klicke in der Seitenleiste Deiner Verwaltung auf **Netzwerk**.

2. **Port auswählen**\
   Wähle im Abschnitt **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Nimm keine Kachel mit dem Badge **Verbindungsport**, darüber verbinden sich Deine Spieler. Eine Firewall-Freischaltung ist nicht erforderlich. Fehlt der Abschnitt, sind Deinem Server keine zusätzlichen Ports zugewiesen. Melde Dich in dem Fall über ein [Support-Ticket](/tutorials/general/create-support-ticket).

   ![Seite „Netzwerk“, Abschnitt „Frei nutzbare Ports“ mit zwei zusätzlichen Ports, der Port 169.254.169.254:25570 ist markiert](images/02-freier-port.webp)

> [!WARNING]
> Verwende **keinen** Port aus dem Abschnitt **Spiel-Ports**, auch nicht den **Spiel-Port**! BlueMap benötigt einen separaten Port. Mehr dazu in [Netzwerk und Ports verstehen](/tutorials/gameserver/understand-network-and-ports).

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Navigiere im **Datei-Browser** zur Webserver-Config von BlueMap.
   - **Fabric/Forge**: `config/bluemap/webserver.conf`
   - **Paper/Spigot/Bukkit**: `plugins/BlueMap/webserver.conf`

2. **Port-Zeile suchen**\
   Öffne die Datei und suche nach der Zeile:

   ```text
   port: 8100
   ```

3. **Port ersetzen**\
   Ersetze `8100` mit Deinem gewählten Port aus Schritt 2.

   ```text
   port: DEIN_PORT
   ```

4. **Änderungen speichern**\
   Speichere die Datei.

   ![Datei webserver.conf von BlueMap im Dialog „Datei bearbeiten“ mit der Zeile port: 25570, der Button „Speichern“ ist markiert](images/03-webserver-conf.webp)

5. **Download erlauben**\
   Öffne im selben Ordner die `core.conf` und setze `accept-download: false` auf `accept-download: true`. Speichere auch diese Datei. Ohne diese Einstellung rendert BlueMap keine Karte.

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Karte aufrufen**\
   Öffne die Web-Karte im Browser unter:

   ```text
   http://DEINE_SERVER_IP:DEIN_PORT
   ```

> [!TIP]
> Beim ersten Start rendert BlueMap die komplette Welt. Das kann je nach Weltgröße viele Stunden dauern. In der `core.conf` kannst Du die Renderleistung anpassen, falls Dein Server zu stark belastet wird.
