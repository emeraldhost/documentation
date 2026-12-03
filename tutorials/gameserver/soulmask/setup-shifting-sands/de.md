---
slug: "shifting-sands-einrichten"
language: "de"
title: "So richtest Du Shifting Sands auf Deinem Soulmask Server ein"
description: "Shifting Sands DLC auf einem Soulmask Server einrichten"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Shifting Sands einrichten"
sort: 14
related: ["gameserver/soulmask/kick-ban-players", "gameserver/soulmask/set-admin-password", "gameserver/soulmask/set-server-password", "gameserver/soulmask/change-save-interval"]
---

Shifting Sands ist die Wüstenkarte aus dem gleichnamigen DLC. Auf Deinem Server stellst Du sie im **Config-Editor** als Map ein.

> [!WARNING]
> Für die Shifting Sands Map benötigen alle Spieler das **Shifting Sands DLC**.

## Shifting Sands als Map wählen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map auswählen**\
   Wähle im Bereich **Welt und Speichern** im Feld **Karte** die Map **Shifting Sands** aus.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Beim ersten Wechsel auf Shifting Sands startet der Server eine neue Welt. Die Welt von Cloud Mist Forest bleibt erhalten und wird wieder geladen, wenn Du im Feld **Karte** zurück auf **Cloud Mist Forest** wechselst. Mehr dazu unter [Map ändern](/tutorials/gameserver/soulmask/change-map).

## Cross-Map-Verbund aus zwei Servern

In einem Cross-Map-Verbund laufen Cloud Mist Forest und Shifting Sands gleichzeitig auf zwei Servern, und Spieler reisen zwischen beiden Maps. Dafür braucht der Server zusätzliche Startparameter für die Server-ID und die Adresse des Hauptservers.

> [!IMPORTANT]
> Diese Startparameter kannst Du derzeit nicht selbst in der Verwaltung setzen, der **Config-Editor** bietet dafür keine Felder. Einen Cross-Map-Verbund kannst Du deshalb im Moment nicht selbst einrichten. Jeder Soulmask Server läuft mit genau einer Map, die Du im Feld **Karte** wählst.
