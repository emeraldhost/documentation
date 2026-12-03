---
slug: "crossplay-aktivieren"
language: "de"
title: "So aktivierst Du Crossplay auf Deinem 7 Days to Die Server"
description: "Crossplay für Xbox und PlayStation auf einem 7 Days to Die Server aktivieren"
tags: []
date: "2025-09-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["7-days-to-die"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Crossplay aktivieren"
sort: 4
related: ["gameserver/7-days-to-die/add-admin", "gameserver/7-days-to-die/add-mods", "gameserver/7-days-to-die/add-savegame", "gameserver/7-days-to-die/change-map"]
---

Du kannst Crossplay aktivieren, damit Xbox- und PlayStation-Spieler Deinem Server beitreten können.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen anpassen**\
   Setze die folgenden Werte:

   | Einstellung | Kategorie | Wert |
   |-------------|-----------|------|
   | **Maximale Spieler** | **Allgemein** | höchstens `8` |
   | **Crossplay** | **Server und Leistung** | an |
   | **Easy Anti-Cheat** | **Server und Leistung** | an |
   | **EOS-Sperren ignorieren** (Expertenmodus) | **Server und Leistung** | aus |

   **EOS-Sperren ignorieren** siehst Du erst, wenn Du oben in den **Expertenmodus** wechselst. Ab Werk ist die Einstellung aus.

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**.

> [!NOTE]
> Crossplay ist auf maximal 8 Spieler begrenzt.

> [!WARNING]
> Ändere diese Werte nicht direkt in der `serverconfig.xml`. Die Verwaltung übergibt `ServerMaxPlayerCount`, `ServerAllowCrossplay`, `EACEnabled` und `IgnoreEOSSanctions` bei jedem Start aus dem **Config-Editor**, die Werte in der Datei haben deshalb keine Wirkung.
