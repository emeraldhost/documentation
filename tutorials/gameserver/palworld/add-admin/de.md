---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Palworld Server hinzu"
description: "Admin auf einem Palworld Server hinzufügen"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/palworld/broadcast-message", "gameserver/palworld/adjust-hunger-stamina", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-drop-rate"]
---

Du kannst über ein Admin-Passwort Dir und anderen Spielern Admin-Rechte vergeben.

## Admin Passwort festlegen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Admin-Passwort finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Allgemein**. Dort findest Du das Feld **Admin-Passwort**.

3. **Admin-Passwort setzen**\
   Trage das gewünschte Admin-Passwort ein. Erlaubt sind nur Buchstaben, Zahlen, `-` und `_`. Ab Werk ist ein Standard-Passwort eingetragen, ändere es unbedingt.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**.

> [!WARNING]
> Setze das Admin-Passwort nicht direkt in der `PalWorldSettings.ini`, da es beim nächsten Serverstart von der Verwaltung überschrieben wird.

## Als Admin anmelden

1. **Server beitreten**\
   Tritt Deinem Server bei.

2. **Chat öffnen**\
   Drücke `Enter`, um den Chat zu öffnen.

3. **Admin-Login**\
   Gib folgenden Befehl ein:

   ```text
   /AdminPassword DeinAdminPasswort
   ```

> [!NOTE]
> Die Admin-Anmeldung gilt nur für die aktuelle Sitzung. Nach einem Neuverbinden musst Du den Befehl erneut eingeben.

> [!TIP]
> Teile das Admin-Passwort nur mit vertrauenswürdigen Spielern. Jeder mit dem Passwort kann sich Admin-Rechte vergeben.
