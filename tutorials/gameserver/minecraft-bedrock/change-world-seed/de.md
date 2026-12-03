---
slug: "world-seed-aendern"
language: "de"
title: "So änderst Du den World-Seed auf Deinem Minecraft Bedrock Server"
description: "Schritt-für-Schritt-Anleitung, wie Du den World-Seed auf Deinem Minecraft Bedrock Edition Server änderst."
tags: []
date: "2025-06-27"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "World-Seed ändern"
sort: 17
related: ["gameserver/minecraft-bedrock/change-view-distance", "gameserver/minecraft-bedrock/change-world-border", "gameserver/minecraft-bedrock/create-backup", "gameserver/minecraft-bedrock/delete-world"]
---

Der World-Seed legt fest, wie die Welt generiert wird. Er wirkt sich **nur auf neu generierte Welten** aus – Deine bestehende Welt behält ihren Seed. Damit der neue Seed greift, braucht der Server deshalb eine neue Welt.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Minecraft Bedrock Edition Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Seed eintragen**\
   Trage in der Gruppe **Welt** im Feld **Seed** den gewünschten Seed ein, zum Beispiel `1111132940`. Der Config-Editor schreibt ihn als `level-seed` in die Datei `server.properties`.

4. **Neue Welt festlegen**\
   Trage im Feld **Weltname** in derselben Gruppe einen neuen Namen ein. Der Server erzeugt beim nächsten Start unter diesem Namen eine neue Welt mit Deinem Seed, Deine alte Welt bleibt im Ordner `worlds` erhalten.

   > [!NOTE]
   > Möchtest Du den bisherigen Weltnamen behalten, lösche stattdessen Deine alte Welt, wie unter [Welt löschen](/tutorials/gameserver/minecraft-bedrock/delete-world) beschrieben. Ohne einen dieser beiden Schritte lädt der Server einfach Deine alte Welt weiter und der neue Seed bleibt wirkungslos.

5. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**. Die Welt wird nun mit Deinem neuen Seed erzeugt.

> [!CAUTION]
> Löschst Du Deine alte Welt, geht sie unwiderruflich verloren. Erstelle vorher ein [Backup](/tutorials/gameserver/minecraft-bedrock/create-backup), falls Du sie später noch benötigst.

> [!TIP]
> Den Seed einer bestehenden Welt findest Du heraus, indem Du im Spiel den Befehl `/seed` eingibst. Lässt Du das Feld **Seed** leer, generiert der Server einen zufälligen Seed.
