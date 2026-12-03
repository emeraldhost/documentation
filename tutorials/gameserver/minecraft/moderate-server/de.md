---
slug: "server-moderieren"
language: "de"
title: "Minecraft Java Edition Server moderieren"
description: "Deinen Minecraft Java Edition Server auf der Seite Spieler, per Ingame-Chat oder über die Konsole moderieren"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server moderieren"
sort: 19
related: ["gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/change-weather"]
---

Spieler, die stören, kickst oder bannst Du bequem auf der Seite **Spieler** in der Verwaltung Deines Servers, per Befehl im Ingame-Chat oder über die **Konsole**.

## Server im Dashboard moderieren

Auf der Seite **Spieler** kickst, bannst und entbannst Du Spieler ohne Befehle.

1. **Spieler-Seite öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Aktion wählen**\
   Öffne in der Spielerliste das Menü **…** am Ende der Zeile des Spielers und wähle **Kicken**, **Bannen** oder **Entbannen**. **Kicken** geht nur, wenn Dein Server läuft und der Spieler online ist. Gebannte Spieler findest Du im Tab **Gebannt**.

   ![Spielerliste mit dem geöffneten Menü von Jonas, die Einträge „Kicken“ und „Bannen“ sind markiert](images/01-spieler-menue.webp)

3. **Bestätigen**\
   Bestätige im Dialog mit **Kicken**, mit **Bannen** (je nach gewählter Dauer **Dauerhaft bannen** oder **Für … Tage bannen**) bzw. mit **Bann aufheben**. Ist der Spieler gerade online, trennt ihn der Bann sofort. Eine IP-Sperre hebt **Entbannen** nicht auf, dafür nutzt Du `pardon-ip`.

   ![Dialog zum Bannen von Jonas mit der Auswahl der Dauer, der Button „Dauerhaft bannen“ ist markiert](images/02-bannen.webp)

Ausführlich beschrieben ist das in [Spieler kicken und bannen](/tutorials/gameserver/minecraft/kick-ban-players) und [Spieler verwalten](/tutorials/gameserver/minecraft/manage-players).

## Server über den Ingame-Chat moderieren

> [!WARNING]
> Stelle sicher, dass Du die notwendigen Rechte besitzt, um den Befehl auszuführen! Hier findest Du eine Anleitung, wie Du Dir OP-Rechte gibst: [Anleitung](/tutorials/gameserver/minecraft/grant-op-rights)

1. **Chat öffnen**\
   Öffne den Chat, standardmäßig mit der Taste `T`.

2. **Befehl eingeben**\
   Nutze einen der folgenden Moderations-Befehle im Chat:

    ```text
    /ban <spieler> [<grund>]    # Bannt den Spieler vom Server
    /ban-ip <spieler | IP-Adresse> [<grund>]    # Bannt die Spieler-IP vom Server
    /pardon <spieler>    # Entbannt den Spieler vom Server
    /pardon-ip <IP-Adresse>    # Entbannt die Spieler-IP vom Server
    /kick <spieler> [<grund>]    # Kickt den gewünschten Spieler vom Server
    ```

## Server über die Server-Konsole moderieren

> [!WARNING]
> In der Konsole müssen alle Befehle ohne `/` eingegeben werden!

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Konsole öffnen**\
   Klicke in der linken Seitenleiste auf **Konsole**. Alternativ findest Du die Box **Live Konsole** auch in der **Übersicht** Deines Servers.

3. **Befehl eingeben**\
   Verwende einen der folgenden Moderations-Befehle in der Konsole:

    ```text
    ban <spieler> [<grund>]    # Bannt den Spieler vom Server
    ban-ip <spieler | IP-Adresse> [<grund>]    # Bannt die Spieler-IP vom Server
    pardon <spieler>    # Entbannt den Spieler vom Server
    pardon-ip <IP-Adresse>    # Entbannt die Spieler-IP vom Server
    kick <spieler> [<grund>]    # Kickt den gewünschten Spieler vom Server
    ```

   ![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl kick Jonas Bitte neu verbinden ist markiert](images/03-konsole-kick.webp)
