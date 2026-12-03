---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Citadel Forged with Fire Server hinzu"
description: "Admin auf einem Citadel Forged with Fire Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["citadel-forged-with-fire"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/citadel-forged-with-fire/add-savegame", "gameserver/citadel-forged-with-fire/create-backup", "gameserver/citadel-forged-with-fire/download-savegame", "gameserver/citadel-forged-with-fire/join-server"]
---

Citadel Forged with Fire kennt zwei Wege zu Adminrechten:

- **Admin-Passwort**: Wer sich im Spiel mit diesem Passwort einloggt, hat Adminrechte. Du gibst das Passwort einfach an die Personen weiter, die Adminrechte bekommen sollen.
- **Admin-Liste**: Spieler, deren SteamID64 auf der Liste **Admins** steht, sind Admins, ohne das Passwort zu brauchen.

> [!IMPORTANT]
> Nach der Installation ist als Admin-Passwort der Platzhalter `BitteAendereMich` hinterlegt. Ändere ihn unbedingt, bevor Dein Server öffentlich erreichbar ist – sonst kann sich jeder, der den Platzhalter kennt, Adminrechte verschaffen.

## Admin-Passwort setzen

1. **Verwaltung öffnen**\
   Öffne die **Verwaltung** Deines Servers und wechsle zum **Config-Editor**.

2. **Passwort eintragen**\
   Trage im Bereich **Server** im Feld **Admin-Passwort** Dein gewünschtes Passwort ein. Leerzeichen und die Zeichen `"` und `\` sind nicht erlaubt, das Feld darf nicht leer sein.

3. **Server neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**, damit das neue Passwort übernommen wird.

> [!CAUTION]
> **Passwort nur in der Verwaltung setzen**\
> Gespeichert wird das Admin-Passwort in der `Game.ini` im Abschnitt `[/script/citadel.socialmanager]` beim Wert `Password=`. Diesen Wert schreibt die Verwaltung bei jedem Serverstart aus dem Feld **Admin-Passwort** neu. Eine Änderung direkt in der Datei oder im Spiel per `/admin_update <neues Passwort>` ist deshalb nach dem nächsten Neustart wieder überschrieben.

## Spieler zur Admin-Liste hinzufügen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers, wechsle zum **Config-Editor** und dort zum Bereich **Spieler und Rechte**.

2. **Spieler eintragen**\
   Trage in der Gruppe **Spielerlisten** in der Liste **Admins** die [SteamID64](/tutorials/gameserver/steamid64-find-out) des Spielers ein und klicke auf **Hinzufügen**. Die Liste nimmt nur die SteamID64 an: 17 Ziffern, beginnend mit `7656119`.

3. **Server neu starten**\
   Starte Deinen Server neu. Änderungen an den Spielerlisten gelten nach dem nächsten Neustart.

Die Verwaltung schreibt die Einträge als `AdminSteamIDs=` in den Abschnitt `[/script/citadel.socialmanager]` der `Game.ini`.

> [!TIP]
> In derselben Gruppe findest Du auch die Liste **Whitelist**: Sobald dort jemand steht, dürfen nur noch diese Spieler beitreten. Trage Dich dann auch selbst ein.

> [!WARNING]
> Steht mindestens ein Spieler auf der Liste **Admins**, schaltet das Spiel die Anmeldung per Admin-Passwort ab. Nutze dann nur noch die Liste.

> [!WARNING]
> Wer das Admin-Passwort kennt, hat volle Adminrechte auf Deinem Server – inklusive Befehlen zum Kicken, Bannen und Löschen von Charakteren. Gib es nur an Personen weiter, denen Du vertraust, und verwende ein anderes Passwort als das Beitrittspasswort Deines Servers.

## Als Admin einloggen

1. **Server beitreten**\
   Tritt Deinem Server bei. Wie Du ihn findest, steht unter [Server beitreten](/tutorials/gameserver/citadel-forged-with-fire/join-server).

2. **Chat öffnen**\
   Öffne im Spiel das Chatfenster.

3. **Einloggen**\
   Gib folgenden Befehl mit Deinem Admin-Passwort ein:

   ```text
   /admin_login <Passwort>
   ```

   > [!NOTE]
   > Der Befehl `/iamgod <Passwort>` macht dasselbe – es ist lediglich ein alternativer Name für denselben Befehl.

4. **Rechte nutzen**\
   Ab sofort stehen Dir die Adminbefehle zur Verfügung, zum Beispiel `/who` für eine Liste aller eingeloggten Spieler.

## Adminrechte wieder ablegen

Möchtest Du Deine Adminrechte für die laufende Sitzung wieder abgeben, gibst Du im Chat ein:

```text
/admin_logout
```

> [!NOTE]
> Die Adminrechte gelten pro Sitzung. Nach einem Verbindungsabbruch oder einem Serverneustart musst Du Dich mit `/admin_login` erneut anmelden.

## Remote Console im Browser nutzen

Alternativ zum Ingame-Chat kannst Du Adminbefehle über die eingebaute Remote Console im Browser ausführen – praktisch, wenn Du gerade nicht im Spiel bist.

> [!CAUTION]
> **Zusätzlichen Port anlegen**\
> Die Remote Console benötigt einen **eigenen Port**, der weder Game Port noch Query Port ist. Welche Ports Deinem Server zugewiesen sind, siehst Du in der **Übersicht** der Verwaltung unter **Zusätzliche Ports**. Ohne freigegebenen Port ist die Oberfläche von außen nicht erreichbar.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Game.ini öffnen**\
   Öffne folgende Datei:

   ```text
   /Citadel/Saved/Config/WindowsServer/Game.ini
   ```

4. **Abschnitt ergänzen**\
   Trage folgenden Abschnitt ein und setze bei `WebServerPort` den freien zusätzlichen Port aus Deiner Verwaltung:

   ```ini
   [/script/citadel.remoteconsole]
   WebServerPort=<zusätzlicher Port>
   WebServerUsername=<Benutzername>
   WebServerPass=<Passwort>
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

6. **Oberfläche aufrufen**\
   Rufe im Browser die IP-Adresse Deines Servers zusammen mit dem eingetragenen Port auf:

   ```text
   http://<Server-IP>:<Port>
   ```

   Melde Dich mit den oben gesetzten Zugangsdaten an. Mit `list` beziehungsweise `help` bekommst Du die verfügbaren Befehle angezeigt.

> [!WARNING]
> Trägst Du keine Zugangsdaten ein, gelten die im Server eingebauten Standardwerte. Setze deshalb immer einen eigenen Benutzernamen und ein eigenes Passwort, bevor Du den Port freigibst.

> [!NOTE]
> **Konfigurationsdatei wirkt aufgeräumt**\
> Dein Server schreibt die `Game.ini` beim Beenden neu und lässt dabei Zeilen weg, deren Wert dem Standard des Spiels entspricht. Das ist normal und kein Fehler – Deine eigenen Einträge bleiben erhalten.

> [!NOTE]
> **Wo liegt die Konfiguration?**\
> Die Konfigurationsdateien Deines Servers liegen im Ordner `/Citadel/Saved/Config/WindowsServer/`. Die meisten Einstellungen der `Game.ini` wie Servername, maximale Spieler und Spielraten änderst Du bequemer in der Verwaltung im **Config-Editor**.

> [!TIP]
> Welche Befehle Dir als Admin zur Verfügung stehen und wie Du Spieler entfernst, erfährst Du unter [Spieler kicken & bannen](/tutorials/gameserver/citadel-forged-with-fire/kick-ban-players).
