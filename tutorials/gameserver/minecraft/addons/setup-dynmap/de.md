---
slug: "dynmap-einrichten"
language: "de"
title: "So richtest Du Dynmap auf einem Minecraft Java Edition Server ein"
description: "Dynmap auf einem Minecraft Java Edition Server einrichten"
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
short_title: "Dynmap einrichten"
sort: 2
related: ["gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-pl3xmap"]
---

Dynmap erstellt eine interaktive Web-Karte Deines Minecraft-Servers, die Du im Browser öffnen kannst, ähnlich wie Google Maps für Deine Welt.

> [!WARNING]
> Dynmap benötigt einen **eigenen Port** für den Webserver. Verwende dafür nicht den **Spiel-Port** Deines Servers.

## Schritt 1: Plugin oder Mod installieren

> [!TIP]
> Hat Dein Server in der Seitenleiste den Eintrag **Plugins & Mods**, kannst Du dort nach Dynmap suchen und es direkt installieren. Wie das geht, erfährst Du in [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins) und [Mods hinzufügen](/tutorials/gameserver/minecraft/install-mods). Starte Deinen Server danach neu und mach mit Schritt 2 weiter.

Ohne diese Seite installierst Du Dynmap manuell:

1. **Dynmap herunterladen**\
   Lade Dynmap für Deine Server-Version herunter.
   - Für **Fabric/Forge**: Lade die Mod-Version von [Modrinth](https://modrinth.com/plugin/dynmap) herunter und lege sie in den `mods`-Ordner.
   - Für **Paper/Spigot/Bukkit**: Lade die Plugin-Version von [SpigotMC](https://www.spigotmc.org/resources/dynmap%C2%AE.274/) herunter und lege sie in den `plugins`-Ordner.

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

## Schritt 2: Freien Port wählen

1. **Netzwerk öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Netzwerk**. Dort siehst Du alle Ports, die Deinem Server zugewiesen sind.

2. **Port auswählen**\
   Wähle im Abschnitt **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Diese Ports kannst Du für eigene Dienste wie den Webserver von Dynmap verwenden, egal ob TCP oder UDP. Eine Firewall-Freischaltung ist nicht erforderlich.

   ![Seite „Netzwerk“ mit den Abschnitten „Spiel-Ports“ und „Frei nutzbare Ports“, der freie Port 169.254.169.254:25570 ist markiert](images/01-freier-port.webp)

> [!WARNING]
> Verwende keinen Port aus dem Abschnitt **Spiel-Ports**. Diese Ports nutzt Dein Spiel selbst. Dynmap braucht einen eigenen Port.

> [!NOTE]
> Ist der Eintrag **Netzwerk** ausgegraut, fehlt Dir in Deinem Team das Recht **Netzwerk ansehen**. Fehlt der Abschnitt **Frei nutzbare Ports**, sind Deinem Server keine frei nutzbaren Ports zugewiesen. Melde Dich in dem Fall über ein [Support-Ticket](/tutorials/general/create-support-ticket).

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Navigiere im **Datei-Browser** zur Config-Datei von Dynmap.
   - **Fabric/Forge**: `dynmap/configuration.txt`
   - **Paper/Spigot/Bukkit**: `plugins/dynmap/configuration.txt`

2. **Port-Zeile suchen**\
   Öffne die Datei und suche nach der Zeile:

   ```text
   webserver-port: 8123
   ```

3. **Port ersetzen**\
   Ersetze `8123` mit Deinem gewählten Port aus Schritt 2.

   ```text
   webserver-port: DEIN_PORT
   ```

4. **Änderungen speichern**\
   Speichere die Datei.

   ![Dialog „Datei bearbeiten“ mit der configuration.txt von Dynmap, die Zeile „webserver-port: 25570“ (1) und der Button „Speichern“ (2) sind markiert](images/02-configuration-txt.webp)

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Karte aufrufen**\
   Öffne die Web-Karte im Browser unter:

   ```text
   http://DEINE_SERVER_IP:DEIN_PORT
   ```

> [!TIP]
> Beim ersten Start rendert Dynmap die komplette Welt. Das kann je nach Weltgröße einige Stunden dauern. Anschließend werden nur noch Änderungen neu gerendert.
