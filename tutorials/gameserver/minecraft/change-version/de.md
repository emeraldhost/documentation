---
slug: "version-aendern"
language: "de"
title: "So änderst Du die Version auf einem Minecraft Java Edition Server"
description: "Minecraft-Version, Server-Plattform und Build eines Minecraft Java Edition Servers in der Verwaltung ändern"
tags: []
date: "2023-10-16"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Version ändern"
sort: 3
related: ["gameserver/create-backup", "gameserver/minecraft/change-modpack", "gameserver/minecraft/install-plugins", "gameserver/minecraft/install-mods", "gameserver/use-config-editor"]
---

Mit dem Dialog **Version ändern** stellst Du Deinen Minecraft Java Edition Server auf eine andere Minecraft-Version, eine andere Server-Plattform (z.B. Paper oder Fabric) oder einen anderen Build um. Danach wird die gewählte Version auf Deinem Server neu installiert.

> [!WARNING]
> Beim Versionswechsel wird kein automatisches Backup erstellt. Erstelle vorher selbst ein Backup, siehe [Backup erstellen](/tutorials/gameserver/create-backup). Ein Wechsel zurück auf eine ältere Minecraft-Version kann Deine Welt beschädigen.

## Voraussetzungen

- Ein Minecraft Java Edition Server. Für andere Spiele gibt es den Dialog **Version ändern** nicht.
- Das Team-Recht **Version ändern**, falls Du den Server in einem Team verwaltest. Es ist mit „Kann Daten löschen“ gekennzeichnet.
- Dein Server ist weder abgelaufen noch gesperrt. In diesem Zustand ist der Dialog nicht verfügbar.

## Version ändern öffnen

Den Dialog **Version ändern** erreichst Du in der Verwaltung Deines Servers auf mehreren Wegen:

- Klicke in der Kopfzeile auf das Symbol **Version ändern** (Verzweigungssymbol).
- Klicke in der Kopfzeile auf die angezeigte Minecraft-Version. Beim Überfahren erscheint daneben ein Stift-Symbol.
- Öffne das Dropdown **Aktionen** und wähle **Version ändern**.
- Klicke in der **Übersicht** in der Box **Server Informationen** in der Zeile **Version** auf die Version oder das Stift-Symbol. Hat Dein Server noch keine Version gemeldet, steht dort „Noch nicht gemeldet“.

![Kopfzeile der Verwaltung mit dem Symbol „Version ändern“ (1) und der angezeigten Version Paper 1.21.10 (2)](images/01-version-aendern-oeffnen.webp)

Auf der Seite **Plugins & Mods** bietet Dir das Dashboard je nach Situation einen Button **Auf … umstellen** mit dem Namen einer Plattform an. Er öffnet denselben Dialog, in dem die passende Plattform schon ausgewählt ist.

## Neue Version wählen

> [!IMPORTANT]
> Der Dialog startet nicht mit der aktuellen Einstellung Deines Servers. In jedem Schritt ist zunächst der erste Eintrag der Liste ausgewählt. Prüfe deshalb jeden Schritt, bevor Du auf **Weiter** klickst, sonst wechselst Du womöglich unbemerkt die Plattform oder die Version.

1. **Server Plattform wählen**\
   Wähle im Schritt **Server Plattform** die Server-Software, die Du verwenden möchtest, z.B. Vanilla, Paper oder Fabric. Die Auswahl an Plattformen kann sich mit der Zeit ändern. Ist eine Plattform mit einem Warnsymbol gekennzeichnet, gilt sie als experimentell oder veraltet. Fahre mit der Maus über das Symbol, um den englischsprachigen Hinweis zu sehen.

   ![Dialog „Version ändern“, Schritt „Server Plattform“: die Plattform Paper (1) und der Button „Weiter“ (2) sind markiert](images/02-server-plattform.webp)

   > [!NOTE]
   > Plugins laufen auf Plugin-Plattformen wie Paper oder Spigot, Mods auf Mod-Loadern wie Fabric, Forge oder NeoForge. Wechselst Du die Plattform, funktionieren Deine bisherigen Plugins oder Mods unter Umständen nicht mehr.

2. **Release-Kanal wählen**\
   Wähle im Schritt **Release-Kanal** zwischen **Stabil (empfohlen)** und **Snapshot (experimentell)**. Für einen normalen Server ist **Stabil (empfohlen)** die richtige Wahl.

3. **Minecraft Version wählen**\
   Wähle im Schritt **Minecraft Version** die gewünschte Version. Die Liste lässt sich durchsuchen, z.B. nach `1.21`.

   ![Dialog „Version ändern“, Schritt „Minecraft Version“: die Liste ist nach 1.21 durchsucht, der erste Eintrag 1.21.11 ist markiert](images/03-minecraft-version.webp)

4. **Build wählen**\
   Wähle im Schritt **Build** den Build der Server-Software. Neben **Neueste (empfohlen)**, das auch die Build-Nummer zeigt (z.B. **Neueste (empfohlen): Build #132**), findest Du ältere Builds als **Build #** mit Nummer. Mit **Neueste (empfohlen)** bekommst Du den neuesten Build der gewählten Version.

5. **Auswahl überprüfen**\
   Im Schritt **Überprüfung** siehst Du unter **Zusammenfassung der Änderungen** Deine Auswahl für **Server Plattform**, **Release-Kanal**, **Minecraft Version** und **Build**. Stimmt etwas nicht, gehst Du mit **Zurück** zum betreffenden Schritt.

6. **Reinstallations-Option wählen**\
   Unter **Reinstallations-Optionen** entscheidest Du, was mit den Dateien auf Deinem Server passiert:

   - **Nur Version ändern** (vorausgewählt): Deine Dateien bleiben erhalten, die gewählte Version wird darüber installiert.
   - **Version ändern + Datenlöschung**: Alle Dateien auf dem Server werden gelöscht, danach wird die gewählte Version frisch installiert.

   ![Dialog „Version ändern“, Schritt „Überprüfung“: die Zusammenfassung mit Paper, Stabil (empfohlen), 1.21.11 und Neueste (empfohlen): Build #132 (1) und die vorausgewählte Option „Nur Version ändern“ (2)](images/04-ueberpruefung.webp)

   > [!CAUTION]
   > Mit **Version ändern + Datenlöschung** verlierst Du alle Dateien auf dem Server, auch Deine Welten, Plugins, Mods und Konfigurationen. Das lässt sich nur mit einem vorher erstellten Backup rückgängig machen.

7. **Änderungen anwenden**\
   Klicke auf **Änderungen anwenden**. Der Dialog weist Dich mit **Warnung: Server-Neustart erforderlich** darauf hin, dass der Versionswechsel einen Neustart erfordert. Darunter empfiehlt Dir der Hinweis **Backup empfohlen**, vor dem Versionswechsel ein Backup zu erstellen. Beide Hinweise siehst Du, wenn Du im Schritt nach unten scrollst.

   ![Dialog „Version ändern“, Schritt „Überprüfung“ bis zum Ende gescrollt: die Hinweise „Warnung: Server-Neustart erforderlich“ und „Backup empfohlen“, der Button „Änderungen anwenden“ ist markiert](images/05-aenderungen-anwenden.webp)

## Was nach dem Anwenden passiert

- Statt der Verwaltung siehst Du die Meldung „Deine neue Version wird installiert“. Die gewählte Version wird eingerichtet, das dauert meist nur ein paar Minuten. Sobald alles fertig ist, geht es auf der Seite von selbst weiter.
- Braucht die gewählte Version eine andere Java-Version, stellt das Dashboard die Java-Version Deines Servers automatisch passend um.
- War ein Modpack installiert, verknüpft das Dashboard es nach dem Versionswechsel nicht mehr mit Deinem Server. Auf der Seite **Modpacks** erscheint kein **Aktuell installiertes Modpack** mehr. Mit **Nur Version ändern** bleiben die Dateien des Modpacks auf dem Server liegen, mit **Version ändern + Datenlöschung** werden sie gelöscht. Wie Du ein Modpack wieder installierst, liest Du unter [Modpack ändern](/tutorials/gameserver/minecraft/change-modpack).
- Minecraft-Version, Plattform und Build stellst Du nur über diesen Dialog ein. Im **Config-Editor** findest Du dafür keine Felder.

## Java-Version von Hand ändern

Brauchst Du eine andere Java-Version als die automatisch eingestellte, z.B. für ein älteres Modpack, änderst Du sie im **Config-Editor**. Dafür brauchst Du ebenfalls das Recht **Version ändern**.

Bei jedem weiteren Versionswechsel stellt das Dashboard die Java-Version wieder auf die passende um. Eine von Hand gewählte Java-Version musst Du danach erneut einstellen.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Java-Version wählen**\
   Wähle in der Karte **Java-Version** die gewünschte Version. Die Version, die Deine Minecraft-Version braucht, ist mit **empfohlen** markiert.

   ![Karte „Java-Version“ im Config-Editor, die Auswahl „Java 21 empfohlen“ und der Button „Speichern“ sind markiert](images/06-java-version.webp)

3. **Speichern und neu starten**\
   Klicke auf **Speichern**. Danach erscheint „Gespeichert. Starte Deinen Server neu, damit er mit der neuen Java-Version läuft.“ Starte Deinen Server neu.

> [!TIP]
> Erkennt das Dashboard beim Start in der Konsole eine unpassende Java-Version, öffnet sich der Dialog **Nicht unterstützte Java-Version**. Wähle dort unter **Java-Version auswählen** eine Version und klicke auf **Docker Image aktualisieren**. Dein Server wird danach neu gestartet. Dafür brauchst Du in einem Team die Rechte **Version ändern** und **Starten & Stoppen**.

## Wann der Versionswechsel nicht möglich ist

- Du kannst die Version höchstens 10-mal pro Stunde ändern.
- Solange auf Deinem Server gerade eine Config-Änderung gespeichert oder eine Welt-Aktion ausgeführt wird, wird der Versionswechsel abgelehnt. Warte, bis sie abgeschlossen ist, und versuche es dann erneut.

> [!TIP]
> Nach einem Plattformwechsel installierst Du passende Erweiterungen mit [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins) oder [Mods installieren](/tutorials/gameserver/minecraft/install-mods). Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
