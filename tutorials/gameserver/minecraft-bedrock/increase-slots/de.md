---
slug: "slots-erhoehen"
language: "de"
title: "So erhöhst Du die Slots auf einem Minecraft Bedrock Edition Server"
description: "Minecraft Bedrock Edition Gameserver Slots erhöhen - Schritt-für-Schritt Anleitung für Vanilla Server."
tags: []
date: "2025-06-19"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Slots erhöhen"
sort: 9
related: ["gameserver/minecraft-bedrock/enable-allowlist", "gameserver/minecraft-bedrock/grant-op-rights", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/kick-ban-players"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Minecraft Bedrock Edition Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Spieleranzahl anpassen**\
   Trage in der Gruppe **Allgemein** im Feld **Maximale Spieler** die gewünschte Anzahl ein. Erlaubt sind Werte von `1` bis `100`, nach der Installation steht hier `10`.

4. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**.

Der Config-Editor schreibt den Wert als `max-players` in die Datei `server.properties`.

> [!WARNING]
> **Wichtig:** Stelle sicher, dass Dein Server genügend Ressourcen (wie RAM und CPU) zur Verfügung hat, um die erhöhte Spieleranzahl zu unterstützen.
