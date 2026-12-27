---
slug: "rollen-und-rechte-verwalten"
language: "de"
title: "So verwaltest Du Rollen und Rechte in Deinem Team"
description: "Rollen im Team verstehen, eigene Rollen erstellen, Rechte vergeben und Mitgliedern eine andere Rolle geben"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Rollen und Rechte verwalten"
sort: 2
related: ["general/teams/create-and-switch-teams", "general/teams/leave-or-delete-team", "general/teams/transfer-services"]
---

Jedes Mitglied Deines Teams hat eine **Rolle**. Die Rolle ist ein Bündel aus Rechten und legt fest, was das Mitglied mit den Servern und Domains des Teams tun darf. In dieser Anleitung erfährst Du, welche Rollen es gibt, wie Du eigene Rollen anlegst und was jedes einzelne Recht bedeutet.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:59](https://www.youtube.com/watch?v=70itS22ZgZY&t=119s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=70itS22ZgZY

## Rollen und Rang verstehen

Jedes neue Team startet mit vier Rollen:

| Rolle | Rechte |
| --- | --- |
| **Inhaber** | Alle Rechte in jedem Bereich. Die Rolle lässt sich weder bearbeiten noch löschen. |
| **Administrator** | Alle Rechte außer denen, die nur der Inhaber hat. |
| **Moderator** | Server verwalten, z.B. Konsole, Datei-Browser, Backups und Welten, aber nicht starten oder stoppen und nichts, was Geld kostet oder das Team selbst verändert. |
| **Benutzer** | Server und Domains ansehen, Metriken ansehen und Tickets nutzen. Das ist die Standardrolle für neue Mitglieder und lässt sich nicht löschen. |

Welche Rechte Moderator und Benutzer am Anfang genau haben, steht unter [Standardrechte der Rollen](#standardrechte-der-rollen).

Die Reihenfolge der Rollen bestimmt ihren **Rang**. Daraus ergeben sich diese Regeln:

- Bearbeiten, verschieben, löschen und vergeben kannst Du nur Rollen, die unter Deiner eigenen stehen.
- Mitglieder ändern oder entfernen kannst Du nur, wenn sie unter Dir stehen. Deine eigene Rolle kann nur jemand über Dir ändern.
- Den Inhaber kann niemand ändern oder aus dem Team entfernen.
- Du kannst nur Rechte vergeben, die Du selbst hast.

## Rollen verwalten öffnen

Rollen verwalten darf der Inhaber und jedes Mitglied mit dem Recht **Rollen verwalten & vergeben**. Den Dialog **Rollen verwalten** erreichst Du auf mehreren Wegen:

- Öffne in der linken Seitenleiste **Meine Teams** und klicke beim aktuellen Team auf **Rollen**.
- Klicke unter **Weitere Teams** auf das Menü (**⋮**) eines Teams und wähle **Rollen**.
- Bist Du in mehreren Teams, öffne in der linken Seitenleiste das Team-Menü, fahre über das Zahnrad-Symbol und wähle **Rollen**.

Links im Dialog siehst Du alle Rollen in ihrer Reihenfolge, rechts die Einstellungen der ausgewählten Rolle.

## Eigene Rolle erstellen

1. **Rolle anlegen**\
   Klicke im Dialog **Rollen verwalten** auf **Rolle erstellen**. Es erscheint eine neue Rolle mit dem Namen „Neue Rolle“.

   ![Dialog „Rollen verwalten“ mit der Rollenliste links und markiertem Button „Rolle erstellen“](images/01-rolle-erstellen.webp)

2. **Namen vergeben**\
   Trag unter **Name** einen Namen mit 2 bis 50 Zeichen ein, z.B. „Builder“.

3. **Rechte einschalten**\
   Unter **Berechtigungen** sind die Rechte nach Bereichen sortiert: **Gameserver**, **Rootserver**, **TeamSpeak**, **Domains** und **Allgemein**. Schalte die gewünschten Rechte einzeln ein oder nutze **Alle an** und **Alle aus** für eine ganze Gruppe.

4. **Speichern**\
   Klicke auf **Speichern**.

> [!NOTE]
> In den Bereichen Gameserver, Rootserver, TeamSpeak und Domains braucht jedes Recht zuerst das Recht zum Öffnen (**Server öffnen** bzw. **Domain öffnen**). Fehlt es, zeigt Dir der Dialog „Schalte zuerst … ein.“ Ohne dieses Recht steht ein Server weiter in der Liste, lässt sich aber nicht öffnen.

Rechte, die Du selbst nicht hast, kannst Du nicht einschalten. Der Dialog markiert sie mit „Dieses Recht hast Du selbst nicht.“ Rechte mit dem Hinweis **Nur der Team-Inhaber** lassen sich für keine Rolle einschalten.

## Rechte einer Rolle ändern

1. **Rolle auswählen**\
   Klicke links im Dialog **Rollen verwalten** auf die Rolle.

2. **Name und Rechte anpassen**\
   Ändere den **Name** oder schalte unter **Berechtigungen** Rechte ein und aus. Rollen mit ungespeicherten Änderungen erhalten einen kleinen Punkt. Du kannst mehrere Rollen nacheinander bearbeiten.

3. **Speichern**\
   Klicke auf **Speichern**. Alle geänderten Rollen werden auf einmal gespeichert.

   ![Dialog „Rollen verwalten“ mit der ausgewählten Rolle Moderator: Feld „Name“ (1), unter „Berechtigungen“ im Bereich Gameserver das gerade eingeschaltete Recht „Starten & Stoppen“ (2) und Button „Speichern“ (3)](images/02-name-und-rechte-anpassen.webp)

Schließt Du den Dialog mit ungespeicherten Änderungen, fragt das Dashboard „Änderungen verwerfen?“. Mit **Verwerfen** gehen die Änderungen verloren.

## Reihenfolge ändern

Ziehe eine Rolle in der Liste an die gewünschte Stelle und klicke auf **Speichern**. Der Inhaber steht immer ganz oben, die Standardrolle immer ganz unten. Rollen auf oder über Deiner eigenen Stufe kannst Du nicht verschieben.

## Rolle löschen

1. **Löschen wählen**\
   Klicke im Dialog **Rollen verwalten** neben der Rolle auf das Papierkorb-Symbol.

2. **Bestätigen**\
   Bestätige im Dialog **Rolle löschen** mit **Rolle löschen** und klicke anschließend auf **Speichern**.

Mitglieder mit dieser Rolle bekommen danach die Standardrolle. Die Rolle **Inhaber** und die Standardrolle (markiert mit **Standard**) lassen sich nicht löschen.

## Einem Mitglied eine andere Rolle geben

1. **Mitglieder öffnen**\
   Öffne **Meine Teams** und klicke beim aktuellen Team auf **Mitglieder**. Bei einem Team unter **Weitere Teams** findest Du **Mitglieder** im Menü (**⋮**) seiner Karte. Die Mitglieder sind nach Rollen gruppiert.

2. **Mitglied auswählen**\
   Klicke auf das Mitglied. Rechts siehst Du seine Rolle und unter **Rechte**, welche Rechte es hat.

3. **Rolle wählen**\
   Wähle unter **Rolle** die neue Rolle. Die neuen Rechte gelten sofort.

   ![Dialog „Mitglieder“ mit dem ausgewählten Mitglied emma (1) und der Auswahl „Rolle“ (2)](images/03-rolle-waehlen.webp)

Siehst Du statt der Auswahl nur die Rolle mit einem Schloss-Hinweis, steht das Mitglied auf oder über Deiner Stufe oder Dir fehlt das Recht **Rollen verwalten & vergeben**.

## Alle Rechte im Überblick

Die Spalte „Hinweis“ zeigt die Warnung, die der Dialog bei riskanten Rechten anzeigt, und ob ein Recht nur dem Inhaber gehört.

### Gameserver

| Recht | Was es erlaubt | Hinweis |
| --- | --- | --- |
| **Server öffnen** | Die Seite des Servers öffnen. Grundlage für alle anderen Gameserver-Rechte. | |
| **Starten & Stoppen** | Den Server starten, stoppen, neu starten und den Ruhezustand einstellen. | |
| **Konsole: Befehle senden** | Befehle an den Server senden. Mitlesen kann jeder, der den Server öffnen darf. | **Voller Spielzugriff** |
| **Anzeigename ändern** | Den Namen ändern, unter dem der Server im Dashboard steht. Im Spiel ändert sich nichts. | |
| **Datei-Browser** | Server-Dateien im Browser ansehen, hochladen, bearbeiten und löschen. | **Voller Dateizugriff** |
| **SFTP-Zugangsdaten ansehen** | Die SFTP-Zugangsdaten sehen. Das Passwort gilt für alle Gameserver im Team. | **Voller Dateizugriff** |
| **SFTP-Passwort zurücksetzen** | Ein neues SFTP-Passwort erzeugen. Das alte gilt danach für alle Gameserver im Team nicht mehr. | **Betrifft das ganze Team** |
| **Backups** | Backups erstellen, wiederherstellen und löschen. | **Kann Daten löschen** |
| **Datenbanken** | MySQL-Datenbanken erstellen und löschen. | **Kann Daten löschen** |
| **Config-Editor** | Einstellungen wie Spielmodus oder Spielerzahl ändern, ohne Dateien zu öffnen. | |
| **Welten** | Welten und Spielstände ansehen, wechseln, anlegen, hochladen, herunterladen und löschen. | **Kann Daten löschen** |
| **Spieler verwalten** | Spieler ansehen, kicken, bannen und Listen wie Whitelist oder Admins pflegen. | |
| **Spiel-Instanzen** | Weitere Instanzen mit eigenen Welten anlegen, umbenennen, wechseln und löschen. | **Kann Geld kosten**, **Nur der Team-Inhaber** |
| **Netzwerk ansehen** | IP-Adresse und Ports des Servers ansehen. | |
| **Metriken** | Verlauf von CPU, RAM und Spielern ansehen. | |
| **Geplante Aufgaben** | Automatische Aufgaben einrichten, z.B. tägliche Neustarts oder Backups. | |
| **Server neu installieren** | Den Server komplett neu installieren. Welten, Configs und Plugins werden dabei gelöscht. | **Kann Daten löschen** |
| **Version ändern** | Minecraft-Version, Server-Software oder Java-Version wechseln. | **Kann Daten löschen** |
| **Plugins & Mods** | Minecraft-Plugins und -Mods suchen und installieren. Nur für Minecraft Java Edition. | |
| **Modpacks** | Minecraft Modpacks suchen und installieren. Nur für Minecraft Java Edition. | **Kann Daten löschen** |
| **Addons verwalten** | Kostenpflichtige Addons wie zusätzlichen Speicherplatz hinzufügen oder entfernen. | **Kostet Geld**, **Nur der Team-Inhaber** |

### Rootserver

| Recht | Was es erlaubt | Hinweis |
| --- | --- | --- |
| **Server öffnen** | Die Seite des Servers öffnen. Grundlage für alle anderen Rootserver-Rechte. | |
| **Starten & Stoppen** | Den Server starten, stoppen und neu starten. | |
| **VNC-Konsole** | Direkt auf den Bildschirm des Servers zugreifen, auch wenn SSH nicht geht. | **Voller Serverzugriff** |
| **Anzeigename ändern** | Den Namen ändern, unter dem der Server im Dashboard steht. | |
| **Backups** | Backups erstellen, wiederherstellen und löschen. | **Kann Daten löschen** |
| **SSH-Schlüssel fürs Team** | SSH-Schlüssel für das ganze Team freigeben und von Servern entfernen. | |
| **ISO-Images** | Ein Installationsmedium einlegen und wieder auswerfen. | |
| **Netzwerk & rDNS** | IP-Adressen ansehen und den Rückwärtsnamen der IP (rDNS) ändern. | |
| **Firewall** | Firewall-Regeln des Servers ansehen und ändern. | |
| **Root-Passwort anzeigen und zurücksetzen** | Das Root-Passwort ansehen und ein neues erzeugen. Das alte gilt danach nicht mehr. | |
| **Metriken** | Verlauf von CPU, RAM und Netzwerk ansehen. | |
| **Geplante Aufgaben** | Automatische Aufgaben einrichten, z.B. tägliche Neustarts. | |
| **Server neu installieren** | Den Server komplett neu installieren. Alle Daten werden dabei gelöscht. | **Kann Daten löschen** |
| **CPU-Typ ändern** | Festlegen, welche Prozessor-Funktionen der Server nutzen kann. Der Server startet dabei neu. | |
| **Addons verwalten** | Kostenpflichtige Addons wie zusätzlichen Speicherplatz hinzufügen oder entfernen. | **Kostet Geld**, **Nur der Team-Inhaber** |

### TeamSpeak

| Recht | Was es erlaubt | Hinweis |
| --- | --- | --- |
| **Server öffnen** | Die Seite des Servers mit Channel-Viewer öffnen. Grundlage für alle anderen TeamSpeak-Rechte. | |
| **Starten & Stoppen** | Den Server starten, stoppen und neu starten. | |
| **TeamSpeak-Einstellungen** | Den Servernamen im TeamSpeak, das Passwort und die Slots ändern. | |
| **Anzeigename ändern** | Den Namen ändern, unter dem der Server im Dashboard steht. | |
| **Backups** | Backups erstellen, wiederherstellen und löschen. | **Kann Daten löschen** |
| **Berechtigungsschlüssel (Tokens)** | Schlüssel erstellen, mit denen Nutzer im TeamSpeak Rechte bekommen, auch Admin-Rechte. | **Vergibt Admin-Rechte** |
| **Sperren (Bans)** | Gesperrte Nutzer ansehen und Sperren aufheben. | |
| **Metriken** | Verlauf der belegten Slots und der Verbindungsqualität ansehen. | |
| **Geplante Aufgaben** | Automatische Aufgaben einrichten, z.B. tägliche Neustarts. | |
| **Server neu installieren** | Den Server komplett neu installieren. Kanäle, Berechtigungen und Einstellungen werden dabei gelöscht. | **Kann Daten löschen** |
| **Addons verwalten** | Kostenpflichtige Addons hinzufügen oder entfernen. | **Kostet Geld**, **Nur der Team-Inhaber** |

### Domains

| Recht | Was es erlaubt | Hinweis |
| --- | --- | --- |
| **Domain öffnen** | Die Seite der Domain öffnen. Grundlage für alle anderen Domain-Rechte. | |
| **DNS-Einträge** | Festlegen, wohin die Domain zeigt, und einen Server mit der Domain verbinden. | |
| **Weiterleitungen** | URL-Weiterleitungen erstellen, bearbeiten und löschen. | |
| **Nameserver** | Die Nameserver der Domain ändern. | |
| **Auth-Code für Anbieterwechsel abrufen** | Den Code abrufen, mit dem die Domain zu einem anderen Anbieter umziehen kann. | **Domain kann umziehen**, **Nur der Team-Inhaber** |
| **Domain übertragen** | Die Domain in ein anderes Team verschieben oder an einen anderen Nutzer übertragen. | **Gibt Domain ab**, **Nur der Team-Inhaber** |

### Allgemein

| Recht | Was es erlaubt | Hinweis |
| --- | --- | --- |
| **Für das Team bestellen** | Neue Server und Domains für das Team bestellen und Test-Server anfordern. | **Kostet Geld**, **Nur der Team-Inhaber** |
| **Server & Domains verlängern** | Server und Domains verlängern, abgelaufene wiederherstellen und die automatische Verlängerung schalten. | **Kostet Geld**, **Nur der Team-Inhaber** |
| **Ressourcen ändern** | Mehr oder weniger Leistung buchen, die Klasse wechseln oder einen Test-Server umwandeln. | **Kostet Geld**, **Nur der Team-Inhaber** |
| **Subdomains** | Eine kostenlose Adresse für Server anlegen oder löschen. Gilt für alle Server im Team. | |
| **Server übertragen** | Einen Server in ein anderes Team verschieben oder an einen anderen Nutzer übertragen. | **Gibt Server ab**, **Nur der Team-Inhaber** |
| **Tickets anzeigen** | Eigene und für das Team freigegebene Tickets ansehen. | |
| **Tickets erstellen** | Neue Support-Tickets im Namen des Teams erstellen. | |
| **Antworten & schließen** | Auf Tickets antworten und eigene Tickets schließen. | |
| **Mitglieder einladen** | Neue Mitglieder per E-Mail einladen. | **Gibt Teamzugang** |
| **Mitglieder entfernen** | Bestehende Mitglieder aus dem Team entfernen. | |
| **Rollen verwalten & vergeben** | Rollen anlegen, bearbeiten, sortieren, löschen und vergeben, jeweils unter der eigenen Rolle. | **Vergibt Rechte** |
| **Teameinstellungen** | Teamname und Avatar ändern. | |
| **Teamaktivität ansehen** | Den Aktivitätsverlauf des Teams einsehen. Der Verlauf ist im Dashboard noch nicht aufrufbar. | |

## Rechte, die nur der Inhaber hat

Diese Rechte sind fest an den Inhaber gebunden. Du kannst sie keiner anderen Rolle geben, auch nicht dem Administrator:

- **Für das Team bestellen**
- **Server & Domains verlängern**
- **Ressourcen ändern**
- **Spiel-Instanzen**
- **Addons verwalten** (Gameserver, Rootserver und TeamSpeak)
- **Auth-Code für Anbieterwechsel abrufen**
- **Server übertragen**
- **Domain übertragen**

So entstehen für das Team keine Kosten, ohne dass der Inhaber davon weiß, und kein Server und keine Domain verlässt das Team ohne ihn.

## Standardrechte der Rollen

So sind Moderator und Benutzer beim Erstellen eines Teams eingestellt. Du kannst beide Rollen jederzeit anpassen.

- **Moderator**\
  Gameserver: **Server öffnen**, **Konsole: Befehle senden**, **Datei-Browser**, **Backups**, **Datenbanken**, **Config-Editor**, **Welten**, **Metriken**, **Geplante Aufgaben**, **Spieler verwalten**. Rootserver: **Server öffnen**, **VNC-Konsole**, **Backups**, **Metriken**. TeamSpeak: **Server öffnen**, **TeamSpeak-Einstellungen**, **Backups**, **Metriken**. Domains: **Domain öffnen**, **DNS-Einträge**. Allgemein: **Subdomains**, alle drei Ticket-Rechte und **Teamaktivität ansehen**.
- **Benutzer**\
  **Server öffnen** und **Metriken** für Gameserver, Rootserver und TeamSpeak, **Domain öffnen** sowie alle drei Ticket-Rechte.

> [!WARNING]
> Rechte wie **Datei-Browser**, **SFTP-Zugangsdaten ansehen** oder **VNC-Konsole** geben vollen Zugriff auf die Daten Deiner Server. Vergib sie nur an Personen, denen Du vertraust. Das SFTP-Passwort gilt für alle Gameserver im Team.

> [!TIP]
> Wie Du ein Mitglied entfernst oder ein Team verlässt, erfährst Du unter [Team verlassen, Mitglied entfernen oder Team löschen](/tutorials/general/teams/leave-or-delete-team).

Wenn etwas nicht klappt, [öffne im Dashboard ein Support-Ticket](/tutorials/general/create-support-ticket).
