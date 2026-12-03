---
slug: "txadmin-aktivieren"
language: "de"
title: "So aktivierst Du txAdmin auf Deinem FiveM Server"
description: "txAdmin auf einem FiveM Server aktivieren und zum ersten Mal aufrufen"
tags: []
date: "2026-08-07"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["fivem"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "txAdmin aktivieren"
sort: 2
related: ["gameserver/fivem/add-resources", "gameserver/fivem/create-backup", "gameserver/fivem/import-database", "gameserver/fivem/join-server"]
---

**txAdmin** ist die Web-Oberfläche zur Verwaltung Deines FiveM Servers. Damit steuerst Du Deinen Server im Browser, verwaltest Spieler und Admins, bearbeitest die `server.cfg` über den CFG Editor und siehst die Live-Konsole. txAdmin ist bereits Teil des FXServers und muss nur eingeschaltet werden.

## Was Du vorher brauchst

- Einen hinterlegten [Lizenz Key](/tutorials/gameserver/fivem/set-license-key), damit Dein Server überhaupt startet
- Einen **Cfx.re Account**, denn der erste txAdmin-Account wird zwingend mit einem Cfx.re Account verknüpft

## txAdmin aktivieren

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **txAdmin einschalten**\
   Schalte im Bereich **Server und txAdmin** die Einstellung **txAdmin** ein.

   > [!NOTE]
   > Schaltest Du **txAdmin** wieder aus, startet Dein Server direkt mit der `server.cfg` und ohne Web-Oberfläche.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## txAdmin aus der Verwaltung öffnen

Ist txAdmin eingeschaltet, verlinkt die Verwaltung die Web-Oberfläche an mehreren Stellen. Jeder dieser Links öffnet txAdmin in einem neuen Tab:

| Ort | Was Du dort siehst |
| --- | --- |
| **Übersicht**, Box **Server Informationen** | Die Zeile **txAdmin** mit dem Link **Öffnen** |
| Seite **Spieler** | Den Hinweis „Spieler verwaltest Du in txAdmin“ mit dem Button **txAdmin öffnen** |
| **Config-Editor**, solange die Einrichtung in txAdmin noch offen ist | Den Hinweis „server.cfg ist noch nicht eingerichtet“ mit dem Button **txAdmin öffnen** |

Auf der Seite **Spieler** siehst Du weiterhin, wer gerade online ist. Banns und Admins legst Du, solange txAdmin aktiv ist, in txAdmin fest. Mehr dazu liest Du unter [Spieler verwalten](/tutorials/gameserver/manage-players).

Im **Config-Editor** bearbeitest Du mit eingeschaltetem txAdmin die `server.cfg` Deines txAdmin-Profils. Bis die Einrichtung in txAdmin abgeschlossen ist, steht dort „Schließe zuerst die Einrichtung in txAdmin ab. Danach bearbeitest Du hier die server.cfg Deines txAdmin-Profils.“ Hast Du die Einrichtung beendet, klicke auf **Erneut prüfen**.

### Hinweis zur PIN

Solange die Einrichtung in txAdmin noch nicht abgeschlossen ist, steht unter dem Link bzw. dem Button zusätzlich: „Beim ersten Login fragt txAdmin nach einer PIN. Du findest sie in der Konsole.“ Mit **Zur Konsole** springst Du direkt zur **Konsole** Deines Servers. Diesen Link siehst Du nur, wenn Du im Team das Recht **Konsole: Befehle senden** hast.

### Wann der Link fehlt

Die Verwaltung zeigt keinen Link zu txAdmin, wenn

- Dir im Team das Recht **Spieler verwalten** fehlt, denn in txAdmin hast Du die volle Kontrolle über Spieler und Admins,
- **txAdmin** im **Config-Editor** ausgeschaltet ist,
- die Verwaltung die IP-Adresse oder den txAdmin-Port Deines Servers nicht kennt oder der Port nicht zu den Ports Deines Servers gehört.

### Adresse von Hand aufrufen

Fehlt der Link, setzt Du die Adresse selbst zusammen. Du brauchst die IP-Adresse Deines Servers und den txAdmin-Port. Den Port findest Du im **Config-Editor** im **Expertenmodus** unter **txAdmin-Port**. Er wird automatisch vergeben und lässt sich nicht ändern.

```text
http://169.254.169.254:TXADMIN-PORT
```

Ersetze `169.254.169.254` durch die IP-Adresse Deines Servers und `TXADMIN-PORT` durch Deinen txAdmin-Port.

> [!NOTE]
> Der txAdmin-Port ist **nicht** mit dem Game-Port identisch. txAdmin gibt die vollständige Adresse beim Start auch in der Server-Konsole aus (siehe nächster Abschnitt).

## PIN aus der Server-Konsole ablesen

Solange noch kein txAdmin-Account existiert, erzeugt txAdmin beim Start eine vierstellige PIN und zeigt sie in der Server-Konsole an. Mit dieser PIN legst Du Deinen ersten Account an.

1. **Konsole öffnen**\
   Öffne die **Konsole** in der Verwaltung, z.B. über den Link **Zur Konsole** neben dem PIN-Hinweis.

2. **Server starten**\
   Starte Deinen Server, falls er noch nicht läuft, und warte, bis der Start durchgelaufen ist.

3. **Kasten mit PIN suchen**\
   Nach dem Start erscheint in der Konsole ein umrandeter Kasten mit der Adresse der Weboberfläche und darunter der PIN:

   ```text
   All ready! Please access:
   http://your-public-ip:TXADMIN-PORT/
   http://169.254.169.254:TXADMIN-PORT/

   Use the PIN below to register:
   1234
   ```

   > [!NOTE]
   > `your-public-ip` gibt txAdmin wörtlich als Platzhalter aus. Nimm stattdessen die IP-Adresse aus Deiner Verwaltung. `169.254.169.254`, `TXADMIN-PORT` und `1234` stehen hier für Deine IP-Adresse, Deinen tatsächlichen Port und Deine tatsächliche PIN.

> [!WARNING]
> Bei jedem Serverstart wird eine neue PIN erzeugt, die alte ist danach ungültig. Verwende immer die PIN aus dem letzten Start. Sobald ein Account angelegt ist, erscheint keine PIN mehr in der Konsole.

## Account anlegen

1. **Weboberfläche öffnen**\
   Klicke in der Verwaltung auf **txAdmin öffnen** oder in der **Übersicht** auf **Öffnen**. Fehlt der Link, rufe die Adresse wie oben beschrieben von Hand auf.

2. **PIN eingeben**\
   Es erscheint die Seite **No Cfx.re account linked**. Trage dort die vierstellige PIN aus der Konsole ein und klicke auf **Link Account**.

3. **Bei Cfx.re anmelden**\
   Du wirst zur Anmeldung bei Cfx.re weitergeleitet. Melde Dich mit dem Account an, der Dein txAdmin-Hauptadmin werden soll.

4. **Einrichtung abschließen**\
   Zurück in txAdmin siehst Du Deinen verknüpften Cfx.re Account. Vergib ein **Backup Password** und wiederhole es unter **Confirm Password**. Eine **Discord ID** kannst Du optional angeben. Setze anschließend den Haken bei **I have read and agree to the Creator PLA** und klicke auf **Register**.

   > [!TIP]
   > Das Backup Password brauchst Du, wenn Du Dich einmal ohne Cfx.re anmelden musst. Wähle dafür ein eigenes, sicheres Passwort und nicht das Deines Cfx.re Accounts.

Danach ist txAdmin einsatzbereit und führt Dich durch die Einrichtung Deines Servers.

> [!TIP]
> Den Port Deines Servers und die Slot-Grenze setzt txAdmin beim Start selbst. Im txAdmin Setup musst Du dafür nichts eintragen. Mehr dazu liest Du unter [Port einstellen](/tutorials/gameserver/fivem/set-port).

## Was die Verwaltung überschreibt

Einige Zeilen der `server.cfg` im Hauptverzeichnis werden bei **jedem** Serverstart von der Verwaltung neu geschrieben, mit dem Port Deines Servers und den Werten aus dem **Config-Editor**:

```text
endpoint_add_tcp
endpoint_add_udp
sv_hostname
set sv_licenseKey
set steam_webApiKey
sv_maxclients
```

> [!WARNING]
> Nutzt Dein txAdmin-Profil die `server.cfg` aus dem Hauptverzeichnis und bearbeitest Du diese Zeilen von Hand oder im CFG Editor von txAdmin, sind sie beim nächsten Start wieder weg. Alle übrigen Zeilen Deiner `server.cfg` bleiben unangetastet.
>
> Liegt die `server.cfg` Deines txAdmin-Profils an anderer Stelle (z.B. nach einem Recipe), schreibt die Verwaltung dort nichts hinein. Den Port und die Slot-Grenze setzt dann txAdmin, Servername und Lizenzschlüssel änderst Du im **Config-Editor**.

## Zugang zu txAdmin verloren

Wenn Du Dich nicht mehr anmelden kannst, kannst Du die Account-Einrichtung zurücksetzen. Danach zeigt Dir txAdmin beim nächsten Start wieder eine PIN an.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

   > [!WARNING]
   > Der Server muss wirklich gestoppt sein. txAdmin liest die `admins.json` nur beim Start ein und überschreibt Änderungen an der Datei im laufenden Betrieb wieder.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **admins.json löschen**\
   Lösche die Datei `/home/container/txData/admins.json`.

4. **Server starten**\
   Starte Deinen Server und lies die neue PIN aus der Server-Konsole ab. Lege anschließend wie oben beschrieben einen neuen Account an.

> [!IMPORTANT]
> Beim Löschen der `admins.json` gehen **alle** in txAdmin angelegten Admin-Accounts verloren. Erstelle vorher ein [Backup](/tutorials/gameserver/fivem/create-backup).
