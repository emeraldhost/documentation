---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Minecraft Bedrock Edition Server"
description: "Spieler auf einem Minecraft Bedrock Edition Server kicken und bannen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 11
related: ["gameserver/minecraft-bedrock/increase-slots", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/upload-world", "gameserver/minecraft-bedrock/use-tp-command"]
---

Du kannst Spieler per Ingame-Befehl, über die Serverkonsole oder in der Verwaltung auf der Seite **Spieler** kicken. Einen Bann-Befehl hat der Minecraft Bedrock Dedicated Server nicht.

## Spieler kicken

Gib folgenden Befehl im Chat oder in der Serverkonsole ein (in der Konsole ohne `/`):

```text
/kick <Name>
```

Der Spieler wird vom Server entfernt, kann aber erneut beitreten.

> [!TIP]
> Alternativ kickst Du einen Spieler in der Verwaltung auf der Seite **Spieler** über **Spieler kicken** per Gamertag. Das geht nur, solange Dein Server läuft und der Spieler online ist.

## Spieler bannen

Der Bedrock Dedicated Server kennt keinen `/ban`-Befehl und keine Bannliste. Möchtest Du Spieler dauerhaft fernhalten, nutze die [Allowlist](/tutorials/gameserver/minecraft-bedrock/enable-allowlist): Ist sie eingeschaltet, kommen nur die Spieler auf Deinen Server, die Du dort eingetragen hast.

## Spieler entbannen

Da es keine Bannliste gibt, gibt es auch nichts zu entbannen. Steht ein Spieler wegen der Allowlist draußen, trägst Du ihn wie unter [Allowlist aktivieren](/tutorials/gameserver/minecraft-bedrock/enable-allowlist) beschrieben in die Allowlist ein.

## Alle Befehle

| Befehl | Beschreibung |
|--------|-------------|
| `/kick <Name>` | Spieler kicken |
| `allowlist add <Name>` | Spieler zur Allowlist hinzufügen (Serverkonsole) |
| `allowlist remove <Name>` | Spieler von der Allowlist entfernen (Serverkonsole) |
