---
slug: "end-deaktivieren"
language: "de"
title: "So deaktivierst Du den End auf einem Minecraft Java Edition Server"
description: "End auf einem Minecraft Java Edition Server deaktivieren"
tags: []
date: "2026-05-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "End deaktivieren"
sort: 14
related: ["gameserver/minecraft/create-backup", "gameserver/minecraft/delete-world", "gameserver/minecraft/disable-nether", "gameserver/minecraft/disable-locator-bar"]
---

Wenn der End deaktiviert ist, funktionieren End-Portale nicht mehr und Spieler können die End-Dimension nicht betreten. Bereits dort befindliche Spieler werden bei der nächsten Anmeldung in die Oberwelt verschoben.

> [!WARNING]
> Diese Einstellung steht nur auf **Bukkit-basierten Servern** (Paper, Spigot, Purpur, Folia) zur Verfügung, denn sie steht in der Datei `bukkit.yml`. Auf **Vanilla, Forge, Fabric und NeoForge** kann der End nicht über eine Server-Einstellung deaktiviert werden, dort wäre ein Datapack oder Mod nötig.

## End im Config-Editor deaktivieren

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Expertenmodus einschalten**\
   Klicke oben rechts auf **Expertenmodus**. Im **Einfachen Modus** wird diese Einstellung nicht angezeigt.

3. **Einstellung suchen**\
   Klicke links unter **Einstellungen** auf **Welt** oder suche im Feld **Name oder Schlüssel suchen** nach `allow-end`. Die Einstellung heißt **Das Ende erreichbar**.

4. **Einstellung ausschalten**\
   Schalte **Das Ende erreichbar** aus.

   ![Config-Editor im Expertenmodus, Suche „allow-end“: der ausgeschaltete Schalter „Das Ende erreichbar“ ist markiert](images/01-ende-erreichbar.webp)

5. **Speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Neu starten**, denn die Änderung wirkt erst nach einem Neustart. Mit **Ohne Neustart** bleibt der End bis zum nächsten Neustart erreichbar. Alle Optionen findest Du in der Anleitung zum [Config-Editor](/tutorials/gameserver/use-config-editor).

Findest Du die Einstellung nicht, gibt es auf Deinem Server keine `bukkit.yml`. Das ist bei Vanilla, Forge, Fabric und NeoForge der Fall, oder Dein Server wurde noch nie gestartet.

## End manuell in der bukkit.yml deaktivieren

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **bukkit.yml öffnen**\
   Klicke in der linken Seitenleiste auf **Datei-Browser** und öffne die Datei `bukkit.yml` mit einem Doppelklick. Es öffnet sich der Dialog **Datei bearbeiten**. Alternativ verbindest Du Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffnest die Datei dort.

3. **Eintrag suchen**\
   Suche im Abschnitt `settings` nach folgendem Eintrag:

   ```yaml
   allow-end: true
   ```

4. **Wert ändern**\
   Ändere den Wert auf `false`:

   ```yaml
   allow-end: false
   ```

   ![Dialog „Datei bearbeiten“ mit der bukkit.yml, in der zweiten Zeile steht „allow-end: false“, der Button „Speichern“ ist markiert](images/02-bukkit-yml.webp)

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

Mehr zum Bearbeiten von Dateien erfährst Du in der Anleitung zum [Datei-Browser](/tutorials/gameserver/use-file-browser).

> [!TIP]
> Um den End wieder zu aktivieren, schalte **Das Ende erreichbar** wieder ein oder setze den Wert zurück auf `true` und starte den Server neu. Bestehende End-Welten (`world_the_end`) bleiben dabei erhalten.
