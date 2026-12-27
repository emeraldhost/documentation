---
slug: "modpack-aendern"
language: "de"
title: "So änderst Du das Modpack auf einem Minecraft Java Edition Server"
description: "Ein Modpack von CurseForge oder Modrinth auf Deinem Minecraft Java Edition Server installieren, die Version wechseln oder es wieder deinstallieren"
tags: []
date: "2023-10-16"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Modpack ändern"
sort: 6
related: ["gameserver/minecraft/install-mods", "gameserver/minecraft/change-version", "gameserver/minecraft/create-backup", "gameserver/minecraft/join-server"]
---

Ein Modpack ist eine fertig zusammengestellte Sammlung von Mods und Einstellungen. Auf der Seite **Modpacks** in der Verwaltung Deines Servers suchst Du Modpacks von CurseForge und Modrinth, installierst sie, wechselst zwischen ihren Versionen oder deinstallierst sie wieder.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 4:47](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=287s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!WARNING]
> Installieren, Version wechseln und Deinstallieren setzen Deinen Server jedes Mal neu auf. Dabei werden alle Dateien auf dem Server gelöscht, auch Deine Welten, Plugins und Konfigurationen. Das lässt sich nicht rückgängig machen und es wird kein automatisches Backup angelegt. Erstelle deshalb vorher ein [Backup](/tutorials/gameserver/create-backup).

## Voraussetzungen

- Ein Minecraft Java Edition Server, bei dem in der linken Seitenleiste unter **Verwaltung** der Eintrag **Modpacks** erscheint.
- Das Team-Recht **Modpacks**. Ohne dieses Recht ist der Eintrag ausgegraut. Mehr dazu in [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- Dein Server ist nicht gesperrt. Bei einem gesperrten Server sind **Installieren** und **Deinstallieren** deaktiviert.
- Pro Server kannst Du innerhalb einer Stunde bis zu 5 Mal ein Modpack installieren und unabhängig davon bis zu 5 Mal deinstallieren.

## Modpack installieren

1. **Seite Modpacks öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste unter **Verwaltung** auf **Modpacks**.

2. **Modpack suchen**\
   Grenze die Auswahl links mit den Filtern ein. Auf dem Smartphone blendest Du sie über den Button **Filter** ein.

   - **Suche**: Name, ID oder Link des Modpacks
   - **Quelle**: CurseForge oder Modrinth
   - **Spielversion**: eine bestimmte Minecraft-Version oder **Alle Versionen**
   - **Mod Loader**: **Alle Loader**, Forge, Fabric, Quilt oder NeoForge
   - **Sortieren nach**: **Beliebtheit**, **Downloads**, **Kürzlich aktualisiert** oder **Name**
   - **Kategorien**: Modpacks nach Thema filtern, **Alle löschen** hebt die Auswahl auf

   Mit **Filter zurücksetzen** stellst Du alle Filter zurück. Weitere Ergebnisse lädt die Liste beim Scrollen automatisch nach.

   ![Seite „Modpacks“ mit dem Suchbegriff „Create“ im Feld „Suche“ (1), der Quelle CurseForge (2) und dem Button „Details anzeigen“ beim Modpack „All of Create“ (3)](images/01-modpack-suchen.webp)

3. **Details öffnen**\
   Klicke beim gewünschten Modpack auf **Details anzeigen**. Es öffnet sich das Fenster **Modpack installieren**. Links siehst Du die Downloads, das letzte Update und die Anzahl der Versionen.

4. **Version auswählen**\
   Rechts unter **Version auswählen** gibt es für jeden Mod Loader des Modpacks einen eigenen Reiter. Geöffnet ist der Loader mit den meisten Versionen, und die erste Version der Liste ist bereits ausgewählt. Die Liste zeigt zunächst Versionen des Kanals **Release**, hat das Modpack keine, den ersten vorhandenen Kanal. Über das Auswahlfeld neben **Version suchen…** wechselst Du zu **Alle Kanäle** oder zu **Beta** und **Alpha**, wenn das Modpack solche Versionen hat. Zu jeder Version siehst Du den Namen, die Minecraft-Version, die Dateigröße, das Datum und die Downloads. Versionen mit der Markierung **Passt zu Deinem Server** gehören zur Minecraft-Version, die gerade auf Deinem Server läuft.

5. **Installieren klicken**\
   Klicke unten rechts auf **Installieren**.

   ![Fenster „Modpack installieren“ von „All of Create“ mit dem Reiter NeoForge (1), der ausgewählten Version v2.9 mit der Markierung „Passt zu Deinem Server“ (2) und dem Button „Installieren“ (3)](images/02-modpack-installieren.webp)

6. **Installation bestätigen**\
   Es öffnet sich der Dialog **Installation bestätigen** mit dem Hinweis „Die Installation eines Modpacks löst eine NEUINSTALLATION Deines Servers aus!“. Darunter steht:

   - „ALLE bestehenden Serverdaten werden GELÖSCHT“
   - „Der Server wird mit dem Modpack neu aufgesetzt“
   - „Dieser Vorgang ist NICHT rückgängig zu machen“
   - „Erstelle vorher ein Backup, wenn Du etwas davon behalten möchtest“

   Klicke auf **Ja, Modpack installieren**, um fortzufahren, oder auf **Abbrechen**.

   ![Dialog „Installation bestätigen“ mit den vier Hinweisen zur Neuinstallation, der Button „Ja, Modpack installieren“ ist markiert](images/03-installation-bestaetigen.webp)

Eine Meldung bestätigt den Start, nach etwa zwei Sekunden lädt die Seite neu. Während der Server neu aufgesetzt wird, siehst Du in der Verwaltung „Dein Server wird neu eingerichtet“ und „Die Änderung am Modpack wird eingespielt. Das dauert je nach Modpack ein paar Minuten.“ Sobald alles fertig ist, geht es dort von selbst weiter. Je nach Benachrichtigungseinstellungen erhält der Inhaber des Teams zusätzlich die Benachrichtigung „Modpack-Installation gestartet“.

Bei der Installation passiert Folgendes:

- Alle Dateien auf Deinem Server werden gelöscht.
- Server-Plattform, Minecraft-Version und Build werden auf den Mod Loader und die Minecraft-Version des Modpacks umgestellt. Passt die Java-Version Deines Servers nicht dazu, wird sie ebenfalls angepasst.
- Der Server wird mit dem Modpack neu aufgesetzt.

Danach zeigt die Seite **Modpacks** oben die Box **Aktuell installiertes Modpack** mit Name und Version des Modpacks, darunter Plattform und Minecraft-Version.

Bringt das Modpack eine Datei mit Java-Parametern mit, z.B. `user_jvm_args.txt` bei Forge, verwendet Dein Server sie beim Start automatisch. Mehr dazu unter [Java-Parameter festlegen](/tutorials/gameserver/minecraft/set-java-arguments).

## Auf eine andere Version des Modpacks wechseln

Ein Versionswechsel läuft genauso ab wie eine Installation und löscht ebenfalls alle Dateien auf dem Server.

1. **Modpack suchen**\
   Suche auf der Seite **Modpacks** nach Deinem Modpack und klicke auf **Details anzeigen**.

2. **Andere Version wählen**\
   Wähle unter **Version auswählen** die neue Version.

3. **Installieren und bestätigen**\
   Klicke auf **Installieren** und bestätige im Dialog **Installation bestätigen** mit **Ja, Modpack installieren**.

> [!NOTE]
> Änderst Du später die Minecraft-Version über **Version ändern**, wird das installierte Modpack dabei entfernt. Mehr dazu in [Version ändern](/tutorials/gameserver/minecraft/change-version).

## Modpack deinstallieren

1. **Deinstallieren klicken**\
   Klicke oben auf der Seite **Modpacks** in der Box **Aktuell installiertes Modpack** auf **Deinstallieren**.

   ![Box „Aktuell installiertes Modpack“ mit „All of Create - All of Create 1.21.1 - v2.9“, NEOFORGE und 1.21.1, der Button „Deinstallieren“ ist markiert](images/04-installiertes-modpack.webp)

2. **Hinweise lesen**\
   Es öffnet sich der Dialog **Modpack deinstallieren** mit dem Hinweis „Die Deinstallation des Modpacks löst eine NEUINSTALLATION Deines Servers aus!“. Darunter steht:

   - „Das Modpack wird entfernt“
   - „Alle Dateien auf dem Server werden gelöscht, auch Welten, Plugins und Konfiguration“
   - „Der Server wird mit der Basisinstallation neu aufgesetzt“
   - „Die Minecraft Version und der Server Type bleiben erhalten“
   - „Erstelle vorher ein Backup, wenn Du etwas davon behalten möchtest“

3. **Deinstallation bestätigen**\
   Klicke auf **Ja, Modpack deinstallieren**, um fortzufahren, oder auf **Abbrechen**.

   ![Dialog „Modpack deinstallieren“ mit den fünf Hinweisen zur Neuinstallation, der Button „Ja, Modpack deinstallieren“ ist markiert](images/05-modpack-deinstallieren.webp)

Eine Meldung bestätigt den Start, nach etwa zwei Sekunden lädt die Seite neu und Dein Server wird neu aufgesetzt. Server-Plattform und Minecraft-Version bleiben so, wie das Modpack sie eingestellt hat.

> [!CAUTION]
> Auch die Deinstallation löscht vor dem Neuaufsetzen alle Dateien auf Deinem Server, auch Deine Welten, Plugins und Konfigurationen. Erstelle vorher ein [Backup](/tutorials/gameserver/create-backup).

## Modpack auch lokal installieren

Damit Du Dich mit Deinem Server verbinden kannst, brauchst Du das Modpack auch auf Deinem PC. Darauf weist im Fenster **Modpack installieren** die Box **Du brauchst das Modpack auch lokal** hin (auf dem Smartphone ist sie ausgeblendet):

- Modpacks von CurseForge installierst Du zusätzlich im CurseForge-Launcher.
- Modpacks von Modrinth installierst Du zusätzlich in der Modrinth App.

Wähle dort dieselbe Version wie auf Deinem Server. Das gilt für jeden Spieler, der auf Deinen Server möchte: Alle brauchen das Modpack in derselben Version wie Dein Server. Danach verbindest Du Dich mit Deiner Server-IP. Wie das geht, erfährst Du in [Server beitreten](/tutorials/gameserver/minecraft/join-server).

## Fehlerbehebung

- **„Keine Modpacks gefunden“**\
  Für Deine Suche gibt es bei der gewählten Quelle keine Treffer. Unter „Versuch's auf einer anderen Quelle:“ wechselst Du mit einem Klick zur anderen Quelle. Oder Du änderst Suchbegriff und Filter.

- **„Nur über CurseForge herunterladbar“**\
  Der Autor erlaubt den Download des Modpacks nur direkt auf CurseForge. Es lässt sich dann nicht auf Deinem Server installieren, **Installieren** bleibt ausgegraut.

- **„Keine Versionen verfügbar“**\
  Das Modpack hat keine Versionen, die sich auf einem Server installieren lassen. Wähle ein anderes Modpack.

- **„Das Modpack konnte nicht installiert werden. Versuch es gleich noch einmal.“**\
  Die Installation ließ sich nicht starten. Je nach Benachrichtigungseinstellungen erhält der Inhaber des Teams dann die Benachrichtigung „Modpack-Installation fehlgeschlagen“. Versuch es nach kurzer Zeit erneut. Beim Deinstallieren lautet die Meldung „Das Modpack konnte nicht entfernt werden. Versuch es gleich noch einmal.“

- **„Auf Deinem Server läuft gerade ein Vorgang der Weltenverwaltung oder ein Speichern der Konfiguration.“**\
  Warte, bis dieser Vorgang fertig ist, und starte die Installation oder Deinstallation danach erneut.

- **„Zu viele Versuche.“**\
  Du hast das Stundenlimit für Installationen oder Deinstallationen erreicht. Die Meldung nennt Dir, wann Du es wieder versuchen kannst.

- **„Die Installation hat nicht geklappt“**\
  Beim Neuaufsetzen ist ein Fehler aufgetreten. Starte die Installation noch einmal oder klicke auf **Support kontaktieren**.

Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
