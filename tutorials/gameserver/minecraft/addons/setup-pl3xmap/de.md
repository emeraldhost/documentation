---
slug: "pl3xmap-einrichten"
language: "de"
title: "So richtest Du Pl3xMap auf einem Minecraft Java Edition Server ein"
description: "Pl3xMap auf einem Minecraft Java Edition Server einrichten"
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
short_title: "Pl3xMap einrichten"
sort: 3
related: ["gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap"]
---

Pl3xMap erstellt eine schlanke Web-Karte Deines Minecraft-Servers im Vanilla-Render-Stil. Die Karte kannst Du direkt im Browser öffnen.

> [!WARNING]
> Pl3xMap benötigt einen **eigenen Port** für den Webserver. Verwende **nicht** den **Spiel-Port** Deines Servers!

> [!NOTE]
> Pl3xMap funktioniert nur mit **Paper**- oder **Purpur**-Servern. Auf Vanilla-, Spigot-, Forge- oder Fabric-Servern läuft es nicht.

## Schritt 1: Plugin installieren

1. **Plugin installieren**\
   Am einfachsten installierst Du Pl3xMap über die Seite **Plugins & Mods** in Deiner Verwaltung. Such dort nach Pl3xMap und klicke auf **Installieren**. Wie das genau geht, erfährst Du unter [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins).

   ![Seite „Plugins“ mit dem Suchbegriff Pl3xMap im Feld „Suche“ (1), die Quelle Modrinth ist gewählt, der Button „Installieren“ des Plugins Pl3xMap (2)](images/01-pl3xmap-suchen.webp)

   Alternativ lädst Du [Pl3xMap](https://modrinth.com/plugin/pl3xmap) für Deine Server-Version selbst herunter und legst die `.jar`-Datei in den `plugins`-Ordner.

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

## Schritt 2: Freien Port heraussuchen

1. **Netzwerk öffnen**\
   Klicke in Deiner Verwaltung in der Seitenleiste auf **Netzwerk**. Dort findest Du eine Übersicht aller Ports Deines Servers.

2. **Port auswählen**\
   Wähle im Bereich **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Die Kacheln dort heißen **Zusätzlicher Port**. Eine Firewall-Freischaltung ist nicht erforderlich.

   ![Seite „Netzwerk“ mit dem Spiel-Port 169.254.169.254:25565 und drei Kacheln „Zusätzlicher Port“ unter „Frei nutzbare Ports“, die Kachel 169.254.169.254:25570 ist markiert](images/02-freier-port.webp)

> [!WARNING]
> Verwende **keinen** Port aus dem Bereich **Spiel-Ports**! Diese Ports nutzt Dein Spiel selbst. Pl3xMap benötigt einen separaten Port.

> [!NOTE]
> Fehlt der Bereich **Frei nutzbare Ports**, sind Deinem Server keine zusätzlichen Ports zugewiesen. Melde Dich in dem Fall über ein [Support-Ticket](/tutorials/general/create-support-ticket). Mehr zu den Ports erfährst Du unter [Netzwerk und Ports verstehen](/tutorials/gameserver/understand-network-and-ports).

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Klicke in Deiner Verwaltung in der Seitenleiste auf **Datei-Browser** und öffne die Datei `plugins/Pl3xMap/config.yml`. Wie der Datei-Browser funktioniert, erfährst Du unter [Datei-Browser nutzen](/tutorials/gameserver/use-file-browser).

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

   ![Dialog „Datei bearbeiten“ mit der config.yml von Pl3xMap, die Zeile port: 25570 unter internal-webserver (1) und der Button „Speichern“ (2) sind markiert](images/03-pl3xmap-config.webp)

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Karte aufrufen**\
   Öffne die Web-Karte im Browser. Ein Klick auf die Kachel des Ports auf der Seite **Netzwerk** kopiert Dir die Adresse im Format `Adresse:Port`. Setze im Browser `http://` davor:

   ```text
   http://DEINE_SERVER_ADRESSE:DEIN_PORT
   ```
