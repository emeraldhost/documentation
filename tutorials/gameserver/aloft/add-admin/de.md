---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Aloft Server hinzu"
description: "Schritt-für-Schritt-Anleitung, wie Du Admins auf Deinem Aloft-Server hinzufügst."
tags: []
date: "2025-10-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/aloft/activate-private-islands", "gameserver/aloft/add-savegame", "gameserver/aloft/change-number-of-islands", "gameserver/aloft/change-server-name"]
---

Admins legst Du bei Aloft über ihre SteamID64 fest. Das ist eine 17-stellige Zahl, die mit `7656119` beginnt. Du kannst bis zu 14 Admins eintragen.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [Steam64ID](/tutorials/gameserver/steamid64-find-out) herausfindest.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Aloft Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Admins finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Allgemein**. Dort findest Du die Liste **Admins**.

3. **Steam64ID eintragen**\
   Trage Deine Steam64ID als neuen Eintrag in die Liste ein. Für jeden weiteren Admin fügst Du einen eigenen Eintrag hinzu.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**. Die Admins werden beim Start übergeben und gelten erst nach einem Neustart.
