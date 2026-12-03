---
slug: "welt-hochladen"
language: "de"
title: "So lädst Du eine Welt auf einem Minecraft Java Edition Server hoch"
description: "Welt auf einen Minecraft Java Edition Server hochladen"
tags: []
date: "2025-08-18"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt hochladen"
sort: 8
related: ["gameserver/minecraft/delete-world", "gameserver/minecraft/create-backup", "gameserver/minecraft/join-server", "gameserver/minecraft/addons/link-java-with-bedrock"]
---

Am einfachsten lädst Du eine Welt über die Seite **Welten** in Deinem Dashboard hoch. Ist Deine Datei größer, als der Dialog pro Datei erlaubt, nutzt Du stattdessen SFTP.

## Welt vorbereiten

Eine Minecraft-Welt ist ein Ordner, der eine Datei `level.dat` enthält. Nur Ordner mit einer `level.dat` gelten als Welt.

Einzelspieler-Welten findest Du auf Deinem PC im Ordner `.minecraft/saves`. Jeder Unterordner dort ist eine eigene Welt.

## Welt über die Seite Welten hochladen

1. **Welt packen**\
   Packe den Welt-Ordner mit der `level.dat` auf Deinem PC als `.zip` oder `.tar.gz`.

2. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**. Dort siehst Du alle Welten auf Deinem Server.

3. **Hochladen starten**\
   Klicke auf **Hochladen**. Es öffnet sich der Dialog **Welt hochladen**. Vorhandene Welten bleiben dabei erhalten, bis Du etwas anderes entscheidest.

4. **Datei auswählen**\
   Klicke auf **Datei auswählen** oder ziehe die Datei in den Dialog. Unter der Auswahl zeigt der Dialog mit „Bis … pro Datei“, wie groß eine Datei höchstens sein darf. Läuft Dein Server, zeigt der Dialog zusätzlich den Schalter **Server danach wieder starten**. Er gilt, falls der Server für das Übernehmen gestoppt werden muss, z.B. beim Ersetzen einer Welt. Bestätige mit **Hochladen** und lass das Fenster offen, bis der Upload fertig ist.

   ![Dialog „Welt hochladen“ mit dem Ablagefeld, den erlaubten Formaten .zip und .tar.gz und der Grenze pro Datei, der Button „Datei auswählen“ ist markiert](images/01-welt-hochladen.webp)

5. **Übernahme abwarten**\
   Danach schließt sich der Dialog. In der Tabelle siehst Du, wie die Welt entpackt, ihre Struktur geprüft und sie übernommen wird. Ist alles fertig, öffnet sich der Dialog **Welt hochgeladen**.

6. **Neue Welt laden**\
   Der Server lädt beim Start immer die Standardwelt. So machst Du die hochgeladene Welt zur Standardwelt:

   - **Server gestoppt:** Aktiviere im Dialog **Welt hochgeladen** den Schalter **Jetzt als Standard festlegen** und klicke auf **Fertig**. Beim nächsten Start lädt der Server die neue Welt.
   - **Server läuft:** Klicke auf **Fertig**. Öffne auf der Seite **Welten** das Menü (…) in der Zeile der neuen Welt und wähle **Jetzt wechseln**. Es öffnet sich der Dialog **Zu … wechseln**. Bestätige mit **Stoppen, wechseln und starten**. Der Server wird gestoppt, wechselt zur neuen Welt und startet wieder, verbundene Spieler werden dabei kurz getrennt.

   ![Seite „Welten“ mit dem geöffneten Menü der hochgeladenen Welt survival-2024, der Eintrag „Jetzt wechseln“ ist markiert](images/02-jetzt-wechseln.webp)

   Auch später wechselst Du die Welt über dieses Menü: **Als Standard festlegen** (bei gestopptem Server, gilt ab dem nächsten Start) oder **Jetzt wechseln**.

> [!NOTE]
> Nether und Ende gehören zur Welt. Sie werden mit ihr umbenannt, heruntergeladen und gelöscht.

## Wenn es den Namen schon gibt

Gibt es auf Deinem Server schon eine Welt mit dem Namen der hochgeladenen Welt, öffnet sich nach der Prüfung ein Dialog, dessen Titel auf **gibt es schon** endet, z.B. **world gibt es schon**. Dort wählst Du, wie die hochgeladene Welt übernommen wird:

- **Ersetzen**\
  Die vorhandene Welt wird durch die hochgeladene ersetzt. Der Schalter **Vorher Backup erstellen** ist schon eingeschaltet und belegt einen Backup-Platz. Bestätige mit **Backup erstellen und ersetzen**. Sind alle Backup-Plätze belegt, fehlt Dir im Team das Recht für Backups oder ist gerade kein weiteres Backup möglich, ist der Schalter aus und lässt sich nicht einschalten. Ohne Backup heißt der Button **Ersetzen**, und die bisherige Welt lässt sich nicht zurückholen. Läuft der Server, wird er dafür kurz gestoppt. War im Dialog **Welt hochladen** der Schalter **Server danach wieder starten** aktiviert, startet er danach wieder, sonst bleibt er aus.
- **Neuer Name**\
  Beide Welten bleiben erhalten. Unter **Name der neuen Welt** ist schon ein freier Name eingetragen, den Du ändern kannst. Bestätige mit **Als … übernehmen**, z.B. **Als world-2 übernehmen**.

Brichst Du den Dialog ab, wird der Upload verworfen.

Erlaubt Minecraft den Namen der hochgeladenen Welt nicht, endet der Titel des Dialogs auf **geht als Name nicht**. Dann gibst Du der Welt unter **Name der neuen Welt** einen anderen Namen.

## Wenn die Struktur nicht passt

Findet die Prüfung in Deiner Datei keinen Ordner mit einer `level.dat`, öffnet sich der Dialog **Struktur passt nicht**. Unter **Erwartet** siehst Du, was fehlt, und darunter, was in Deiner Datei gefunden wurde. Auf Deinem Server hat sich dabei nichts geändert, die hochgeladene Datei wird wieder gelöscht.

Packe den Welt-Ordner aus `.minecraft/saves` neu und klicke auf **Andere Datei wählen**, um es erneut zu versuchen.

## Hochgeladene Welt umbenennen

Hat Deine hochgeladene Welt einen unpassenden Namen, kannst Du sie auf der Seite **Welten** umbenennen.

1. **Umbenennen wählen**\
   Öffne das Menü (…) in der Zeile der Welt und wähle **Umbenennen**. Es öffnet sich der Dialog **Welt umbenennen**.

2. **Neuen Namen eintragen**\
   Gib den Namen unter **Neuer Name** ein. Erlaubt sind Buchstaben, Ziffern, `_` und `-` mit höchstens 32 Zeichen.

3. **Server danach starten**\
   Lass **Server danach wieder starten** aktiviert. Der Server wird für das Umbenennen kurz gestoppt und danach wieder gestartet.

4. **Welt umbenennen**\
   Klicke auf **Stoppen, umbenennen und starten**. Der Server wird gestoppt, die Welt umbenannt und der Server wieder gestartet.

   ![Dialog „Welt umbenennen“ für survival-2024 mit dem neuen Namen survival (1), dem Schalter „Server danach wieder starten“ (2) und dem Button „Stoppen, umbenennen und starten“ (3)](images/03-welt-umbenennen.webp)

> [!TIP]
> Benennst Du Deine Standardwelt um, wird der neue Name zusätzlich als `level-name` in die `server.properties` geschrieben, damit der Server sie weiterhin lädt.

## Alternative: Welt per SFTP hochladen

Ist Deine Datei größer, als der Dialog erlaubt, zeigt er nach der Auswahl den Hinweis **Größere Welten per SFTP hochladen**. Per SFTP gibt es keine Grenze pro Datei. Unter **Ordner auf dem Server** siehst Du, wohin die Welt gehört, und über **SFTP-Zugangsdaten anzeigen** kommst Du zu Deinen Zugangsdaten.

> [!CAUTION]
> Per SFTP darf die Welt kein Archiv wie z.B. `.zip` sein. Entpacke die Welt vorher.

1. **SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

2. **Welt-Ordner hochladen**\
   Lade den entpackten Welt-Ordner mit der `level.dat` in den Ordner, den der Dialog unter **Ordner auf dem Server** zeigt.

3. **Welt laden**\
   Die Welt erscheint danach auf der Seite **Welten**. Mache sie wie oben beschrieben über das Menü (…) mit **Als Standard festlegen** oder **Jetzt wechseln** zur Standardwelt.

> [!TIP]
> Du kannst auch mehrere Welten parallel auf Deinem Server betreiben, z.B. mit Plugins wie [Multiverse-Core](https://modrinth.com/plugin/multiverse-core).
