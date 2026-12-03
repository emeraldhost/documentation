---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Counter-Strike 2 Server bei"
description: "Einem Counter-Strike 2 Server beitreten"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 4
related: ["gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/configure-server", "gameserver/counter-strike-2/create-backup", "gameserver/counter-strike-2/kick-ban-players"]
---

## Verbindungsdaten finden

> [!NOTE]
> Die IP-Adresse und den Port Deines Servers findest Du in der **Verwaltung** Deines Servers unter der Übersicht. Falls im **Config-Editor** im Feld **Server-Passwort** ein Passwort gesetzt ist, wirst Du beim Beitreten danach gefragt.

## Über den Steam-Server-Browser

1. **Steam öffnen**\
   Öffne den Steam-Client.

2. **Server-Browser öffnen**\
   Klicke oben links auf **Anzeige** und wähle **Spielserver**.

3. **Server hinzufügen**\
   Klicke auf den Tab **Favoriten** und dann unten rechts auf **+**.

4. **Serveradresse eintragen**\
   Gib die IP-Adresse und den Port Deines Servers ein.

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > 169.254.169.254:27015
   > ```

5. **Verbinden**\
   Wähle den Server aus und klicke auf **Verbinden**.

## Über den Servernamen suchen

1. **Steam öffnen**\
   Öffne den Steam-Client.

2. **Server-Browser öffnen**\
   Klicke oben links auf **Anzeige** und wähle **Spielserver**.

3. **Internet-Tab öffnen**\
   Wähle den Tab **Internet** und nutze den Filter, um nach dem Namen Deines Servers zu suchen.

   > [!NOTE]
   > In der öffentlichen Serverliste erscheint Dein Server nur, wenn Du im **Config-Editor** im Feld **Steam-Server-Token** einen Token eingetragen hast, siehe [Server konfigurieren](/tutorials/gameserver/counter-strike-2/configure-server).

4. **Server beitreten**\
   Wähle Deinen Server aus der Liste und klicke auf **Verbinden**.

## Über die Spielkonsole

1. **CS2 starten**\
   Starte Counter-Strike 2.

2. **Konsole öffnen**\
   Drücke `~`, um die Konsole zu öffnen.

   > [!NOTE]
   > Falls die Konsole nicht öffnet, aktiviere sie unter **Einstellungen → Spiel → Entwicklerkonsole aktivieren**.

3. **Verbinden**\
   Gib folgenden Befehl ein:

   ```text
   connect IP:Port
   ```

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > connect 169.254.169.254:27015
   > ```
