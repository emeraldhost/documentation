---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods auf Deinem Minecraft Java Edition Server hinzu"
description: "Mods auf einem Minecraft Java Edition Server installieren"
tags: []
date: "2026-04-12"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 5
related: ["gameserver/minecraft/improve-performance", "gameserver/minecraft/increase-slots", "gameserver/minecraft/install-plugins", "gameserver/minecraft/join-server"]
---

Du kannst Mods auf Deinem Server installieren, um neue Inhalte, Mechaniken oder Verbesserungen hinzuzufügen.

> [!NOTE]
> Mods funktionieren nur mit Mod-fähigen Server-Versionen wie **Forge**, **NeoForge**, **Fabric** oder **Quilt**. Vanilla- oder Paper-Server laden keine Mods. Wenn Du stattdessen Plugins verwenden möchtest, findest Du hier die Anleitung: [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins).

## Mods über das Dashboard installieren (empfohlen)

Über das Dashboard installierst Du Mods direkt auf Deinem Server. Auf der Seite **Plugins & Mods** durchsuchst Du Mods, die zu Deinem Mod-Loader und Deiner Minecraft-Version passen, und installierst sie mit allen nötigen Abhängigkeiten. Mods, die nur im Spiel (also nur auf dem Client) laufen, werden dort ausgeblendet.

### Voraussetzungen

- Du brauchst im Team das Recht **Plugins & Mods**. Ohne dieses Recht ist der Eintrag in der Seitenleiste ausgegraut.
- Dein Server läuft auf einem Mod-Loader wie Fabric, Quilt, Forge oder NeoForge.

### Mod suchen

1. **Seite öffnen**\
   Öffne Deinen Server in der Verwaltung und klicke in der Seitenleiste auf **Plugins & Mods**. Auf einem Mod-Server heißt die Seite **Mods**. Oben steht, aus welchen Quellen die Seite Mods anbietet, z.B. Modrinth und CurseForge, und für welchen Mod-Loader sie sucht.

2. **Mod suchen**\
   Gib im Feld **Suche** den Namen, die ID oder den Link der Mod ein. Bietet die Seite mehrere Quellen an, wählst Du unter **Quelle**, wo gesucht wird. Findet die Suche nichts, schlägt Dir die Seite unter „Versuch's auf einer anderen Quelle:“ die übrigen Quellen vor.

   ![Seite „Mods“ eines Fabric-Servers: Suchbegriff Waystones im Feld „Suche“ (1), die Quelle Modrinth (2) und der Button „Installieren“ der Mod Waystones (3)](images/01-mod-suchen.webp)

3. **Ergebnisse filtern**\
   Sortiere die Ergebnisse über **Sortieren nach** nach **Beliebtheit**, **Downloads** oder **Kürzlich aktualisiert** und grenze sie über die **Kategorien** weiter ein. **Filter zurücksetzen** setzt Suche und Filter zurück. Jede Karte zeigt Dir Name, letzte Aktualisierung, Downloads, Autor und Beschreibung. Über den Button mit dem externen Link öffnest Du die Seite der Mod.

### Mod installieren

1. **Installieren öffnen**\
   Klicke bei der gewünschten Mod auf **Installieren**. Es öffnet sich das Fenster **Installieren**.

2. **Version auswählen**\
   Unter **Version auswählen** ist die neueste Version des Kanals **Release** bereits ausgewählt. Über **Version suchen…** und den Kanal (**Beta**, **Alpha**, **Alle Kanäle**) findest Du andere Versionen. Versionen, die zur Minecraft-Version Deines Servers passen, tragen die Markierung **Kompatibel**.

3. **Abhängigkeiten prüfen**\
   Braucht die Mod weitere Mods, z.B. eine Bibliothek, stehen sie unter **Zusätzliche Abhängigkeiten**. Sie werden automatisch vor der Mod mitinstalliert.

4. **Installation starten**\
   Klicke auf **Installieren**. Gibt es Abhängigkeiten, nennt der Button die Anzahl der Dateien, z.B. **3 Dateien installieren**.

   ![Fenster „Installieren“ von Waystones mit der neuesten, als „Kompatibel“ markierten Version (1), den zusätzlichen Abhängigkeiten Balm und Fabric API (2) und dem Button „3 Dateien installieren“ (3)](images/02-mod-installieren.webp)

5. **Download abwarten**\
   Die Meldung „Installation gestartet“ zeigt, wie viele Dateien heruntergeladen werden. Auf der Karte der Mod siehst Du den Fortschritt mit „Wird heruntergeladen“ und am Ende „Download abgeschlossen“. Die Dateien landen im Ordner `mods`.

6. **Server neu starten**\
   Starte Deinen Server neu, damit die Mod geladen wird.

> [!NOTE]
> Du kannst pro Stunde und Server bis zu 10 Installationen starten, Abhängigkeiten zählen dabei nicht extra. Läuft auf Deinem Server gerade ein Vorgang der Weltenverwaltung oder ein Speichern der Konfiguration, wartest Du, bis er fertig ist.

> [!TIP]
> Komplette Modpacks installierst Du über die Seite **Modpacks** in der Seitenleiste. Mehr dazu erfährst Du in [Modpack ändern](/tutorials/gameserver/minecraft/change-modpack).

### Fehlende Abhängigkeit

Gibt es für eine nötige Abhängigkeit keine Version, die zu Deinem Server passt, zeigt das Fenster „Eine nötige Abhängigkeit fehlt“ mit dem Hinweis „Für … gibt es keine Version, die zu Deinem Server passt. Ohne sie startet er nicht, deshalb ist die Installation gesperrt.“ **Installieren** bleibt dann ausgegraut. Versuche es dann mit einer anderen Version der Mod.

### Nur über die Quelle herunterladbar

Erlaubt der Autor den Download nur direkt bei der Quelle, z.B. bei CurseForge, ist **Installieren** auf der Karte der Mod ausgegraut. Fährst Du mit der Maus darüber, siehst Du „Nur über CurseForge herunterladbar“. Ist nur eine der Abhängigkeiten betroffen, zeigt das Fenster **Installieren** denselben Hinweis und nennt ihre Namen.

1. **Quelle öffnen**\
   Klicke auf der Karte auf den Button mit dem externen Link, bei einer Abhängigkeit im Hinweis auf **Auf CurseForge öffnen**, und lade die Datei dort herunter.

   ![Karte der Mod PixelschmiedeTweaks von CurseForge und dem ausgegrauten Button „Installieren“, der Button zur Seite der Mod auf CurseForge ist markiert](images/03-nur-ueber-curseforge.webp)

2. **Datei hochladen**\
   Lade die Datei im [Datei-Browser](/tutorials/gameserver/use-file-browser) in den Ordner `mods` hoch.

   ![Datei-Browser im Ordner mods, der Button „Dateien hochladen“ ist markiert](images/04-mods-hochladen.webp)

3. **Server neu starten**\
   Starte Deinen Server neu.

### Warum sich eine Mod nicht installieren lässt

Suchst Du ein Projekt über seine ID oder seinen Link, prüft die Seite, ob es auf Deinem Server läuft. Passt es nicht, steht über den Ergebnissen „… lässt sich hier nicht installieren“ mit dem Grund:

| Hinweis | Bedeutung |
| --- | --- |
| „Das ist eine Mod für …, Dein Server läuft auf …“ | Die Mod ist für einen anderen Mod-Loader gebaut. |
| „Das ist ein Plugin und keine Mod.“ | Plugins laufen auf Paper, nicht auf Deinem Mod-Loader. |
| „Diese Mod läuft nur im Spiel und nicht auf einem Server.“ | Die Mod ist nur für den Client gedacht. |
| „Diese Quelle bietet hier keine Mods für … an.“ | Die gewählte Quelle hat nichts für Deinen Mod-Loader. |
| „Das ist keine Mod.“ | Hier gibt es nur Mods für Deinen Mod-Loader. |

Ist das Projekt für eine andere Server-Software gebaut, bietet Dir der Hinweis unter Umständen einen Button **Auf … umstellen** an, der den Dialog **Version ändern** öffnet. Dafür brauchst Du im Team das Recht **Version ändern**.

Steht dort „… passt eventuell noch nicht zu Deinem Server“, ist für die Minecraft-Version Deines Servers noch keine Version der Mod markiert. Ältere Versionen findest Du im Fenster **Installieren**, ob sie auf Deinem Server laufen, ist aber nicht sicher.

Schlägt die Installation fehl, nennt die Meldung „Installation fehlgeschlagen“ den Grund, z.B. „Diese Datei ist nicht für die Minecraft-Version Deines Servers gebaut.“

### Vanilla- und Limbo-Server

Auf einem Vanilla-Server zeigt die Seite „Auf Vanilla laufen weder Plugins noch Mods“, auf einem Limbo-Server „… lädt weder Plugins noch Mods“. Alle Buttons **Installieren** sind dann ausgegraut. Mit **Auf Fabric umstellen** öffnest Du direkt den Dialog **Version ändern** und stellst Deinen Server auf Fabric um. Wie der Wechsel abläuft, erfährst Du unter [Version ändern](/tutorials/gameserver/minecraft/change-version).

![Hinweis „Auf Vanilla laufen weder Plugins noch Mods“ mit den Buttons „Auf Paper umstellen“ und „Auf Fabric umstellen“, „Auf Fabric umstellen“ ist markiert](images/05-vanilla-umstellen.webp)

> [!WARNING]
> Wähle im Dialog **Nur Version ändern**, wenn Deine Dateien erhalten bleiben sollen. **Version ändern + Datenlöschung** löscht alle bestehenden Dateien. Erstelle vorher ein [Backup](/tutorials/gameserver/create-backup).

## Mods manuell per SFTP hinzufügen

Wenn eine Mod nicht im Dashboard zu finden ist, kannst Du sie auch selbst hochladen.

### Wo finde ich Mods?

Mods findest Du auf folgenden Plattformen:

- [Modrinth](https://modrinth.com/mods)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods)

> [!WARNING]
> Lade Mods nur von vertrauenswürdigen Quellen herunter. Mods aus unbekannten Quellen können Schadcode enthalten. Achte darauf, dass die Mod mit Deiner Minecraft-Version und Deinem Mod-Loader (Forge, Fabric etc.) kompatibel ist.

### Mod hochladen

1. **Mod herunterladen**\
   Lade die gewünschte Mod als `.jar`-Datei herunter. Stelle sicher, dass sie zu Deinem Mod-Loader und Deiner Minecraft-Version passt.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

4. **Mod hochladen**\
   Lade die `.jar`-Datei in den Ordner `/mods/` hoch.

5. **Server starten**\
   Starte Deinen Server.

> [!TIP]
> Nach dem ersten Start erstellt die Mod meist einen eigenen Ordner unter `/config/` mit Konfigurationsdateien, die Du anpassen kannst.

## Mod entfernen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Mod löschen**\
   Lösche die `.jar`-Datei der Mod aus dem `/mods/`-Ordner.

3. **Server starten**\
   Starte Deinen Server.

> [!NOTE]
> Die meisten Mods müssen sowohl auf dem Server als auch auf dem Client jedes Spielers installiert sein. Prüfe die Mod-Beschreibung, ob eine clientseitige Installation nötig ist.
