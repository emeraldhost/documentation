---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem No One Survived Server hinzu"
description: "Admin auf einem No One Survived Server hinzufügen"
tags: []
date: "2026-07-31"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["no-one-survived"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/no-one-survived/add-savegame", "gameserver/no-one-survived/change-game-settings", "gameserver/no-one-survived/change-map", "gameserver/no-one-survived/create-backup"]
---

No One Survived kennt **keine Adminliste** und keine Vergabe von Rechten über Steam-IDs. Adminrechte laufen ausschließlich über ein **Admin-Passwort**: Wer es kennt, kann sich im Spiel selbst als Admin anmelden und das Admin-Panel öffnen.

> [!IMPORTANT]
> Jeder, der das Admin-Passwort kennt, hat vollen Admin-Zugriff auf Deinem Server – inklusive Gegenstände erzeugen, Wetter und Zeit ändern sowie Spieler kicken und bannen. Gib es nur an Personen weiter, denen Du vertraust.

## Admin-Passwort setzen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Admin-Passwort eintragen**\
   Trage im Bereich **Allgemein** im Feld **Admin-Passwort** Dein gewünschtes Passwort ein. Es darf höchstens 64 Zeichen lang sein und keine Leerzeichen sowie keines der Zeichen `"`, `'`, `` ` ``, `#`, `;` und `\` enthalten.

4. **Server neu starten**\
   Speichere die Änderung und starte Deinen Server neu. Das Passwort wird nur beim Serverstart eingelesen.

> [!WARNING]
> Die Verwaltung schreibt das Passwort bei jedem Start als `AdminPassword` in den Abschnitt `[ServerSetting]` der Datei `/WRSH/Saved/Config/WindowsServer/Game.ini`. Änderst Du den Eintrag direkt in der Datei, wird er beim nächsten Start überschrieben. Ändere das Passwort deshalb immer im **Config-Editor**.

> [!CAUTION]
> **Standardpasswort ändern**\
> Nach der Installation ist im Feld **Admin-Passwort** ein voreingestelltes Passwort hinterlegt. Ändere es unbedingt. Ein bekanntes Standardpasswort bedeutet, dass sich jeder Spieler auf Deinem Server Adminrechte verschaffen kann.

## Admin-Panel im Spiel öffnen

1. **Server beitreten**\
   Tritt Deinem Server bei – siehe [Server beitreten](/tutorials/gameserver/no-one-survived/join-server).

2. **Panel öffnen**\
   Drücke im Spiel gleichzeitig `Alt` + `Shift` + `O`. Achte darauf, dass es sich um den Buchstaben **O** handelt und nicht um die Ziffer Null.

3. **Anmelden**\
   Gib das Admin-Passwort ein und bestätige die Eingabe.

4. **Adminrechte prüfen**\
   Öffnet sich das Panel mit den Reitern für Gegenstände, Spielwelt und Blacklist, hat der Server Dich als Admin erkannt. Passiert nichts, wurde das Passwort nicht übernommen – prüfe das Feld **Admin-Passwort** im **Config-Editor** und starte den Server neu.

> [!NOTE]
> **Panel schließen**\
> Mit derselben Tastenkombination `Alt` + `Shift` + `O` schließt Du das Panel wieder.

## Was kann ein Admin?

> [!NOTE]
> **Funktionen des Admin-Panels**\
> Das Admin-Panel wird über Schaltflächen bedient, nicht über eingetippte Befehle. Unter anderem findest Du dort:
>
> - **Gegenstände erzeugen** – Kleidung, Nahrung, Materialien, Werkzeuge, Waffen und Fahrzeuge
> - **Spielwelt steuern** – Wetter, Uhrzeit, Jahreszeit sowie das Auffrischen von Beute
> - **Charakterwerte anpassen** – einzelne Werte Deines Charakters erhöhen oder senken
> - **Blacklist** – Spieler kicken, bannen und entbannen, siehe [Spieler kicken & bannen](/tutorials/gameserver/no-one-survived/kick-ban-players)
>
> Welche Reiter und Schaltflächen genau vorhanden sind, kann sich mit Spiel-Updates ändern.

> [!WARNING]
> **Keine Chat- oder Konsolenbefehle**\
> Für No One Survived sind **keine** Admin-Befehle im Chat, keine Serverkonsole und kein RCON dokumentiert. Häufig kursierende Befehle wie `AdminLogin`, `Kick <Spieler>` oder Konfigurationswerte wie `AdminSteamIDs` tauchen in der offiziellen Dokumentation nicht auf – Adminrechte vergibst Du ausschließlich über das Admin-Passwort und das Admin-Panel im Spiel.
