---
slug: "java-mit-bedrock-verknuepfen"
language: "de"
title: "So aktivierst Du Bedrock-Crossplay auf einem Minecraft Java Edition Server"
description: "Crossplay auf einem Minecraft Java Edition Server aktivieren"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Java mit Bedrock verknüpfen"
sort: 8
related: ["gameserver/minecraft/upload-world", "gameserver/minecraft/use-tp-command", "gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-dynmap"]
---

Mit den Plugins **GeyserMC** und **Floodgate** können Spieler der Minecraft Bedrock Edition (Smartphone, Konsole, Windows) auf Deinem Java-Server mitspielen, auch ohne Java-Account.

> [!WARNING]
> GeyserMC benötigt einen **eigenen Port** aus dem Abschnitt **Frei nutzbare Ports**. Verwende **nicht** den **Spiel-Port** Deines Servers.

## Schritt 1: Plugins installieren

1. **Plugins herunterladen**\
   Lade die **Spigot**-Version von [GeyserMC](https://geysermc.org/download?project=geyser) und [Floodgate](https://geysermc.org/download?project=floodgate) herunter.

2. **Plugins hochladen**\
   Lade beide Dateien in den Ordner `plugins` hoch. Falls Du den Ordner nicht siehst, starte Deinen Server einmal, damit er erstellt wird.

   ![Datei-Browser im Ordner plugins mit den hochgeladenen Dateien floodgate-spigot.jar und Geyser-Spigot.jar, beide sind markiert](images/01-plugins-hochladen.webp)

3. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

> [!TIP]
> Statt die Dateien selbst hochzuladen, kannst Du GeyserMC und Floodgate auch in der Verwaltung über die Seite **Plugins & Mods** suchen und installieren. Wie das geht, erfährst Du in [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins).

> [!NOTE]
> Läuft Dein Server **nicht** auf der aktuellen Minecraft-Version, installiere zusätzlich [ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/), damit neuere Bedrock-Clients beitreten können.

## Schritt 2: Freien Port auswählen

1. **Netzwerk öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Netzwerk**. Die Seite zeigt alle Ports, die Deinem Server zugewiesen sind.

2. **Port auswählen**\
   Wähle im Abschnitt **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Diese Ports kannst Du für TCP und UDP verwenden, eine Firewall-Freischaltung ist nicht erforderlich. Ein Klick auf die Kachel kopiert die Adresse mit Port.

   ![Seite „Netzwerk“ mit den Abschnitten „Spiel-Ports“ und „Frei nutzbare Ports“, die Kachel mit 169.254.169.254:25570 ist markiert](images/02-freier-port.webp)

> [!WARNING]
> Verwende **keinen** Port aus dem Abschnitt **Spiel-Ports**, auch nicht den **Spiel-Port** Deines Servers. Diese Ports nutzt Dein Spiel selbst. Nutzt Du weitere Plugins mit eigenem Port (z.B. [Simple Voice Chat](/tutorials/gameserver/minecraft/addons/setup-simple-voice-chat)), benötigt jedes seinen eigenen Port.

> [!NOTE]
> Ist der Eintrag **Netzwerk** ausgegraut, fehlt Dir in Deinem Team das Recht **Netzwerk ansehen**. Siehst Du keinen Abschnitt **Frei nutzbare Ports**, sind Deinem Server keine zusätzlichen Ports zugewiesen.

## Schritt 3: GeyserMC konfigurieren

1. **Config öffnen**\
   Öffne im **Datei-Browser** die Datei `plugins/Geyser-Spigot/config.yml`.

2. **Port eintragen**\
   Suche im Abschnitt `bedrock:` die Zeile `port:` und trage Deinen gewählten Port aus Schritt 2 ein:

   ```yaml
   bedrock:
     port: DEIN_PORT
   ```

3. **Auth-Type prüfen**\
   Suche im Abschnitt `java:` die Zeile `auth-type:` und stelle sicher, dass sie auf `floodgate` steht:

   ```yaml
   java:
     auth-type: floodgate
   ```

4. **Änderungen speichern**\
   Speichere die Datei.

   ![Dialog „Datei bearbeiten“ mit der config.yml von Geyser: port: 25570 unter bedrock und auth-type: floodgate unter java, der Button „Speichern“ ist markiert](images/03-geyser-config.webp)

> [!TIP]
> Die übrigen Einstellungen kannst Du auf den Standardwerten belassen: `address: 0.0.0.0` und `clone-remote-port: false` sind bereits korrekt.

## Schritt 4: Chat für Bedrock-Spieler erlauben

1. **Config-Editor öffnen**\
   Klicke in der linken Seitenleiste auf **Config-Editor** und wechsle in den **Expertenmodus**.

2. **Signierten Chat ausschalten**\
   Schalte in der Gruppe **Spieler und Zugang** die Einstellung **Signierter Chat** (`enforce-secure-profile`) aus. Andernfalls können Bedrock-Spieler nicht chatten.

   ![Config-Editor im Expertenmodus, Suche „Signierter Chat“, Karte „Spieler und Zugang“: der ausgeschaltete Schalter „Signierter Chat“ ist markiert](images/04-signierter-chat.webp)

3. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**: Lass **Neu starten** ausgewählt und bestätige mit **Stoppen, speichern und starten**. Ist Dein Server gestoppt, wird direkt gespeichert, starte ihn danach. Beim Start werden alle Änderungen aktiv, auch die aus Schritt 3.

> [!NOTE]
> Die `server.properties` überschreibt der Server beim Stoppen. Ändere den Wert deshalb nicht im laufenden Betrieb im **Datei-Browser**, sondern über den **Config-Editor**, der den Server zum Speichern stoppt.

## Schritt 5: Mit Bedrock verbinden

1. **Server hinzufügen**\
   Starte Minecraft Bedrock Edition, klicke auf **Spielen**, wechsle in den Reiter **Server** und wähle **Server hinzufügen**.

2. **Verbindungsdaten eintragen**\
   Trage als **Serveradresse** die IP-Adresse Deines Servers ein und ersetze den vorausgefüllten Port `19132` durch **Deinen gewählten Port** aus Schritt 2.

3. **Verbinden**\
   Speichere den Server und verbinde Dich.

> [!NOTE]
> Bedrock-Spieler erscheinen auf dem Server standardmäßig mit einem `.` vor dem Namen. So kommt es nicht zu Konflikten mit Java-Accounts.

> [!TIP]
> **Verbindung testen**\
> In der Server-Konsole kannst Du mit `geyser connectiontest <Server-IP> <Port>` prüfen, ob Dein Bedrock-Port erreichbar ist.

> [!WARNING]
> **Hinweis für bestehende Setups**\
> Nach älteren Anleitungen wurde die Datei `key.pem` aus dem Floodgate-Ordner in den Geyser-Ordner kopiert. Das ist **nicht mehr nötig**. Lösche eine dort vorhandene Kopie, da sie zu Verbindungsfehlern führen kann.
