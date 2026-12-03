---
slug: "op-rechte-vergeben"
language: "de"
title: "So vergibst Du OP-Rechte auf einem Minecraft Java Edition Server"
description: "OP-Rechte auf einem Minecraft Java Edition Server vergeben"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "OP-Rechte vergeben"
sort: 15
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/kick-ban-players", "gameserver/minecraft/fix-server-crashes"]
---

Mit OP-Rechten dürfen Spieler auf Deinem Minecraft Java Edition Server Befehle nutzen. Am einfachsten vergibst Du sie auf der Seite **Spieler** in der Verwaltung Deines Servers, alternativ per Befehl oder über die Datei `ops.json`.

## OP-Rechte im Dashboard vergeben (empfohlen)

Für diesen Weg brauchst Du selbst keine OP-Rechte im Spiel.

1. **Spieler-Seite öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Spieler zum Operator machen**\
   Klicke auf **Spieler hinzufügen**, gib den **Minecraft-Name** ein, wähle unter **Wohin?** die Option **Operator** und klicke auf **Op geben**.\
   Ist Dein Server gestoppt, tragen wir den Spieler mit Level 4 in die Datei `ops.json` ein. Läuft Dein Server, geht der Eintrag als Befehl `op` an die Konsole und der Spieler bekommt das Level, das in der Datei `server.properties` unter `op-permission-level` steht.

   ![Dialog „Spieler hinzufügen“ mit dem Minecraft-Namen Emma (1), der gewählten Option „Operator“ unter „Wohin?“ (2) und dem Button „Op geben“ (3)](images/01-op-geben.webp)

3. **Level anpassen (optional)**\
   Öffne die Detailseite des Spielers und wähle in der Box **Rechte und Zugang** unter **Operator-Level** eine Stufe von 1 bis 4. Über das Menü **…** in der Spielerliste kannst Du außerdem **Op-Level ändern** oder **Op entziehen**.

   ![Spielerliste mit dem geöffneten Menü von Jonas, der Eintrag „Op-Level ändern“ ist markiert](images/02-op-level-aendern.webp)

> [!IMPORTANT]
> Das Operator-Level steht in der Datei `ops.json` und lässt sich nur bei gestopptem Server ändern. Läuft der Server, überschreibt Minecraft die Änderung wieder.

> [!TIP]
> Welches Level neue Operatoren bekommen, legst Du im **Config-Editor** im **Expertenmodus** unter **Stufe für neue OPs** fest. Das ist der Eintrag `op-permission-level` in der Datei `server.properties`, Standard ist `4`.

![Config-Editor im Expertenmodus, Suche „Stufe für neue OPs“, Karte „Spieler und Zugang“: die Einstellung „Stufe für neue OPs“ mit Stufe 4 ist markiert](images/03-stufe-neue-ops.webp)

Alle Funktionen der Seite findest Du unter [Spieler verwalten](/tutorials/gameserver/minecraft/manage-players). Alternativ kannst Du OP-Rechte weiterhin per Befehl oder über die Datei `ops.json` vergeben.

## OP-Rechte über den Ingame-Chat vergeben

> [!WARNING]
> Um diesen Befehl ausführen zu können, musst Du bereits OP-Rechte besitzen. Falls Du diese nicht hast, verwende stattdessen die [Konsole](#konsole) oder die [ops.json](#ops-json)-Methode.

> [!NOTE]
> Spieler erhalten beim Vergeben von OP-Rechten automatisch das OP-Level, das in der Datei `server.properties` unter dem Eintrag `op-permission-level` festgelegt ist.

1. **Server beitreten**\
   Logge Dich auf Deinen Minecraft-Server ein.

2. **Chat öffnen**\
   Öffne den Chat. Standardmäßig mit der Taste `t`.

3. **Befehl eingeben**\
   Gib folgenden Befehl ein, um den Spieler zum Operator zu machen:

   ```text
   /op <spielername>
   ```

<a name="konsole"></a>

## OP-Rechte über die Server-Konsole vergeben

> [!WARNING]
> In der Konsole müssen alle Befehle ohne `/` eingegeben werden!

> [!NOTE]
> Spieler erhalten beim Vergeben von OP-Rechten automatisch das OP-Level, das in der Datei `server.properties` unter dem Eintrag `op-permission-level` festgelegt ist.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Konsole aufrufen**\
   Klicke in der linken Seitenleiste auf **Konsole**. Alternativ nutzt Du in der **Übersicht** die Box **Live Konsole**.

3. **Befehl eingeben**\
   Gib folgenden Befehl ein, um den Spieler zum Operator zu machen:

   ```text
   op <spielername>
   ```

   ![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl op Jonas ist markiert](images/04-konsole-op.webp)

<a name="ops-json"></a>

## OP-Rechte über die Datei ops.json vergeben

1. **Server stoppen**\
   Stoppe Deinen Server, bevor Du die Datei bearbeitest. Läuft er, überschreibt Minecraft die Änderung wieder.

2. **Datei öffnen**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffne die Datei `ops.json`.

3. **Eintrag hinzufügen**\
   Füge innerhalb der eckigen Klammern `[]` folgenden Eintrag ein:

   ```text
   {
       "uuid": "<spieleruuid>",
       "name": "<spielername>",
       "level": 4,
       "bypassesPlayerLimit": false
   }
   ```

4. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!NOTE]
> Wenn Du mehrere Spieler eintragen möchtest, trenne die Einträge mit einem Komma `,`:
>
> ```text
> {
>     "uuid": "<spieler1uuid>",
>     "name": "<spieler1name>",
>     "level": 4,
>     "bypassesPlayerLimit": false
> },
> {
>     "uuid": "<spieler2uuid>",
>     "name": "<spieler2name>",
>     "level": 4,
>     "bypassesPlayerLimit": false
> }
> ```

<a name="op-level"></a>

### OP-Level

| Level | Beschreibung |
|-------|--------------|
| 1 | Kann geschützte Spawn-Bereiche verändern |
| 2 | Kann Befehlsblöcke bearbeiten und grundlegende Befehle nutzen (ausgenommen Level 3-4 Befehle) |
| 3 | Darf Sanktionen wie `/kick`, `/ban` usw. ausführen |
| 4 | Hat volle administrative Kontrolle, inkl. Serverbefehlen wie `/stop` |

> [!NOTE]
> `bypassesPlayerLimit` erlaubt es dem Spieler, auch dann dem Server beizutreten, wenn das Spielerlimit erreicht ist.

> [!TIP]
> Die UUID eines Spielers kannst Du z.B. bei **NameMC** anhand seines Namens herausfinden.
