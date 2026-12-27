---
slug: "plugins-installieren"
language: "de"
title: "So installierst Du Plugins auf einem Minecraft Java Edition Server"
description: "Plugins auf einem Minecraft Java Edition Server installieren"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Plugins installieren"
sort: 4
related: ["gameserver/minecraft/increase-slots", "gameserver/minecraft/install-mods", "gameserver/minecraft/join-server", "gameserver/minecraft/kick-ban-players"]
---

Du kannst Plugins auf Deinem Server installieren, um neue Funktionen, Verwaltungstools oder Spielmechaniken hinzuzufügen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 4:16](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=256s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Plugins laufen nur auf Plugin-Servern wie **Paper** oder einem Proxy wie **Velocity**. Vanilla-Server laden keine Plugins. Wenn Du stattdessen Mods (Forge, Fabric etc.) verwenden möchtest, findest Du hier die Anleitung: [Mods hinzufügen](/tutorials/gameserver/minecraft/install-mods).

## Plugins über das Dashboard installieren (empfohlen)

Über das Dashboard installierst Du Plugins direkt auf Deinem Server. Auf der Seite **Plugins & Mods** suchst Du passende Plugins, wählst die Version und installierst sie samt Abhängigkeiten.

### Voraussetzungen

- Du brauchst im Team das Recht **Plugins & Mods**. Ohne dieses Recht ist der Eintrag in der Seitenleiste ausgegraut.
- Den Eintrag **Plugins & Mods** gibt es nur bei Minecraft Java Edition Servern.

### Plugin suchen

1. **Seite öffnen**\
   Öffne Deinen Server in der Verwaltung und klicke in der Seitenleiste auf **Plugins & Mods**. Auf einem Plugin-Server heißt die Seite **Plugins**. Oben steht, aus welchen Quellen die Seite Plugins anbietet, z.B. Modrinth, CurseForge oder Hangar.

2. **Plugin suchen**\
   Gib im Feld **Suche** den Namen, die ID oder den Link des Plugins ein.

3. **Quelle wählen**\
   Bietet die Seite mehrere Quellen an, wählst Du unter **Quelle**, wo gesucht wird. Findet die Suche nichts, schlägt Dir die Seite unter „Versuch's auf einer anderen Quelle:“ die übrigen Quellen als Buttons vor.

   ![Seitenleiste der Seite „Plugins“ mit dem Suchbegriff EssentialsX im Feld „Suche“ (1) und der Quelle Modrinth (2), darunter „Sortieren nach“ und „Kategorien“](images/01-plugin-suchen.webp)

4. **Ergebnisse sortieren und filtern**\
   Unter **Sortieren nach** wählst Du **Beliebtheit**, **Downloads** oder **Kürzlich aktualisiert**. Unter **Kategorien** grenzt Du die Ergebnisse weiter ein, mit **Alle löschen** hebst Du die Auswahl der Kategorien auf. **Filter zurücksetzen** setzt Suche und Filter zurück.

Jede Karte zeigt Dir Name, letzte Aktualisierung, Downloads, Autor und Beschreibung. Über den Button mit dem externen Link öffnest Du die Seite des Plugins bei der Quelle.

### Plugin installieren

1. **Installieren öffnen**\
   Klicke beim gewünschten Plugin auf **Installieren**. Es öffnet sich das Fenster **Installieren**. Links siehst Du Downloads und Kategorien des Plugins, rechts die Versionen.

   ![Karte des Plugins EssentialsX Chat mit letzter Aktualisierung, Downloads, Autor und Beschreibung, der Button „Installieren“ ist markiert](images/02-plugin-karte.webp)

2. **Version auswählen**\
   Unter **Version auswählen** ist die neueste Version des Kanals **Release** bereits ausgewählt. Mit dem Feld **Version suchen…** findest Du eine bestimmte Version, über den Kanal wechselst Du zu **Beta**, **Alpha** oder **Alle Kanäle**. Versionen, die zur Minecraft-Version Deines Servers passen, tragen die Markierung **Kompatibel**.

3. **Abhängigkeiten prüfen**\
   Braucht das Plugin weitere Plugins, listet das Fenster sie unter **Zusätzliche Abhängigkeiten** mit ihrer Dateigröße auf. Sie werden automatisch mitinstalliert, und zwar vor dem Plugin selbst.

4. **Installation starten**\
   Klicke auf **Installieren**. Gibt es Abhängigkeiten, nennt der Button die Anzahl der Dateien, z.B. **2 Dateien installieren**.

   ![Fenster „Installieren“ von EssentialsX Chat mit der neuesten, als „Kompatibel“ markierten Version (1), der zusätzlichen Abhängigkeit EssentialsX (2) und dem Button „2 Dateien installieren“ (3)](images/03-plugin-installieren.webp)

5. **Download abwarten**\
   Die Meldung „Installation gestartet“ zeigt, wie viele Dateien heruntergeladen werden. Auf der Karte des Plugins siehst Du den Fortschritt mit „Wird heruntergeladen“ und am Ende „Download abgeschlossen“. Die Dateien landen im Ordner `plugins`.

6. **Server neu starten**\
   Starte Deinen Server neu, damit das Plugin geladen wird.

> [!NOTE]
> Du kannst pro Stunde und Server bis zu 10 Installationen starten, Abhängigkeiten zählen dabei nicht extra. Läuft auf Deinem Server gerade ein Vorgang der Weltenverwaltung oder ein Speichern der Konfiguration, wartest Du, bis er fertig ist.

### Fehlende Abhängigkeit

Gibt es für eine nötige Abhängigkeit keine passende Version, zeigt das Fenster „Eine nötige Abhängigkeit fehlt“ mit dem Hinweis „Für … gibt es hier keine passende Version. Installiere sie selbst, sonst lädt das Plugin nicht.“ Du kannst das Plugin trotzdem installieren. Lade die fehlende Abhängigkeit dann selbst hoch, wie weiter unten unter „Plugins manuell per SFTP installieren“ beschrieben.

### Nur über die Quelle herunterladbar

Manche Autoren erlauben den Download nur direkt bei der Quelle, z.B. bei CurseForge. Dann ist **Installieren** auf der Karte ausgegraut, und wenn Du mit der Maus darüberfährst, siehst Du „Nur über CurseForge herunterladbar“. Betrifft das eine Abhängigkeit, zeigt das Fenster **Installieren** denselben Hinweis mit dem Button **Auf CurseForge öffnen**. So installierst Du das Plugin trotzdem:

![Karte eines Plugins, das sich nur über CurseForge herunterladen lässt: „Installieren“ ist ausgegraut, der Button mit dem externen Link zu CurseForge ist markiert](images/04-nur-ueber-curseforge.webp)

1. **Quelle öffnen**\
   Klicke auf der Karte auf den Button mit dem externen Link (bei einer Abhängigkeit im Hinweis auf **Auf CurseForge öffnen**) und lade die Datei dort herunter.

2. **Datei hochladen**\
   Lade die Datei im [Datei-Browser](/tutorials/gameserver/use-file-browser) in den Ordner `plugins` hoch.

   ![Datei-Browser im Ordner plugins mit der Datei CoreProtect-CE-24.1.jar, der Button „Dateien hochladen“ ist markiert](images/05-plugins-hochladen.webp)

3. **Server neu starten**\
   Starte Deinen Server neu.

### Warum sich ein Plugin nicht installieren lässt

Suchst Du ein Projekt über seine ID oder seinen Link, prüft die Seite, ob es auf Deinem Server läuft. Passt es nicht, steht über den Ergebnissen „… lässt sich hier nicht installieren“ mit dem Grund:

| Hinweis | Bedeutung |
| --- | --- |
| „Das ist eine Mod für … und kein Plugin.“ | Das Projekt ist eine Mod. Auf Deinem Server laufen nur Plugins. |
| „Das ist kein Plugin.“ | Auf Deinem Server laufen nur Plugins. |
| „Dieses Plugin ist für … gebaut und läuft nicht auf Deinem Server.“ | Das Plugin ist für eine andere Server-Software gebaut. |
| „Diese Quelle bietet keine Plugins für Deinen Server an.“ | Die gewählte Quelle hat nichts für Deine Server-Software. |

Gibt es zu einer Mod auch eine Plugin-Version, nennt die Seite sie mit „Es gibt davon auch eine Plugin-Version: …“. Mit dem Button **Zu …** suchst Du direkt danach, **Auf Modrinth ansehen** öffnet sie bei Modrinth. Unter Umständen bietet Dir der Hinweis auch einen Button **Auf … umstellen** an, der den Dialog **Version ändern** öffnet.

Steht dort „… passt eventuell noch nicht zu Deinem Server“, ist für die Minecraft-Version Deines Servers noch keine Version des Plugins markiert. Ältere Versionen findest Du im Fenster **Installieren**, ob sie auf Deinem Server laufen, ist aber nicht sicher.

Schlägt die Installation fehl, nennt die Meldung „Installation fehlgeschlagen“ den Grund, z.B. „Diese Datei passt nicht zur Software Deines Servers.“

### Vanilla- und Limbo-Server

Auf einem Vanilla-Server zeigt die Seite „Auf Vanilla laufen weder Plugins noch Mods“, auf einem Limbo-Server „… lädt weder Plugins noch Mods“. Alle Buttons **Installieren** sind dann ausgegraut.

Mit **Auf Paper umstellen** öffnest Du direkt den Dialog **Version ändern** und stellst Deinen Server auf Paper um. Dafür brauchst Du im Team das Recht **Version ändern**. Wie der Wechsel abläuft, erfährst Du unter [Version ändern](/tutorials/gameserver/minecraft/change-version). Nach dem Wechsel zeigt die Seite die Plugins für Deine neue Server-Software.

![Hinweis „Auf Vanilla laufen weder Plugins noch Mods“, der Button „Auf Paper umstellen“ ist markiert](images/06-vanilla-umstellen.webp)

> [!WARNING]
> Wähle im Dialog **Nur Version ändern**, wenn Deine Dateien erhalten bleiben sollen. **Version ändern + Datenlöschung** löscht alle bestehenden Dateien. Erstelle vorher ein [Backup](/tutorials/gameserver/create-backup).

## Plugins manuell per SFTP installieren

Wenn ein Plugin nicht im Dashboard zu finden ist, kannst Du es auch selbst hochladen.

### Wo finde ich Plugins?

Plugins findest Du auf folgenden Plattformen:

- [Modrinth](https://modrinth.com/plugins)
- [Hangar](https://hangar.papermc.io/)
- [SpigotMC](https://www.spigotmc.org/resources/)
- [Bukkit](https://dev.bukkit.org/bukkit-plugins)

> [!WARNING]
> Lade Plugins nur von vertrauenswürdigen Quellen herunter. Plugins aus unbekannten Quellen können Schadcode enthalten.

### Wie lade ich ein Plugin hoch?

1. **Plugin herunterladen**\
   Lade das Plugin als `.jar` Datei herunter.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und navigiere zum `plugins` Ordner.

3. **Plugin hochladen**\
   Lade die `.jar` Datei in den `plugins` Ordner hoch.

4. **Server neu starten**\
   Starte den Server neu, damit das Plugin geladen wird.

> [!TIP]
> Nach dem ersten Start erstellt das Plugin meist einen eigenen Ordner unter `plugins/` mit Konfigurationsdateien, die Du anpassen kannst.

## Wie entferne ich ein Plugin?

1. **Server stoppen**\
   Stoppe den Server.

2. **Plugin löschen**\
   Lösche die `.jar` Datei des Plugins aus dem `plugins` Ordner.

3. **Konfiguration löschen**\
   Lösche optional den zugehörigen Konfigurationsordner unter `plugins/`.

4. **Server neu starten**\
   Starte den Server neu.
