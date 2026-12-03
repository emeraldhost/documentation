---
slug: "admin-werden"
language: "de"
title: "So wirst Du Admin auf einem Arma Reforger Server"
description: "Admin auf einem Arma Reforger Server werden"
tags: []
date: "2026-02-22"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin werden"
sort: 2
related: ["gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/add-savegame", "gameserver/arma-reforger/download-savegame", "gameserver/arma-reforger/kick-ban-players"]
---

Es gibt zwei Möglichkeiten, Admin-Rechte auf Deinem Arma Reforger Server zu erhalten: über ein Admin-Passwort oder über einen Eintrag in der Admin-Liste mit Deiner Steam64-ID oder IdentityId.

## Admin-Passwort festlegen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Passwort setzen**\
   Trage im Feld **Admin-Passwort** Dein gewünschtes Passwort ein.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!WARNING]
> Das Admin-Passwort muss mindestens 3 Zeichen lang sein (höchstens 64), darf keine Leerzeichen enthalten und nicht nur aus Zahlen, + und - bestehen.

## Permanente Admins über Steam64-ID

Alternativ kannst Du Spieler dauerhaft als Admin eintragen, sodass sie das Admin-Passwort nicht brauchen. Eingetragen wird die SteamID64 oder die IdentityId des Spielers.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den Bereich **Spieler und Rechte**.

3. **Admins eintragen**\
   Trage in der Liste **Admins ohne Passwort** die SteamID64 oder die IdentityId ein und klicke auf **Hinzufügen**. Für mehrere Admins wiederholst Du diesen Schritt.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> Deine Steam64-ID findest Du z.B. über unsere Anleitung [SteamID64 herausfinden](/tutorials/gameserver/steamid64-find-out). Mehr zur Admin-Liste erfährst Du unter [Admin hinzufügen](/tutorials/gameserver/arma-reforger/add-admin).

## Ingame als Admin einloggen

1. **Chat öffnen**\
   Trete Deinem Server bei und öffne den Chat mit der Taste `/`.

2. **Befehl eingeben**\
   Gib folgenden Befehl ein:

    ```text
    #login DeinAdminPasswort
    ```

3. **Login bestätigen**\
   Nach erfolgreichem Login erscheint eine Bestätigung.

> [!NOTE]
> Mit `#logout` kannst Du Dich wieder vom Admin-Status abmelden. Mit `#roles` kannst Du prüfen, welche Rechte Du aktuell besitzt.

## Nützliche Admin-Befehle

| Befehl | Beschreibung |
|--------|-------------|
| `#login <passwort>` | Als Admin einloggen |
| `#logout` | Admin-Status abmelden |
| `#roles` | Aktuelle Rechte anzeigen |
| `#players` | Alle Spieler mit IDs auflisten |
| `#id` | Eigene Spieler-ID anzeigen |
| `#restart` | Laufendes Szenario neustarten |
| `#shutdown` | Server herunterfahren |
