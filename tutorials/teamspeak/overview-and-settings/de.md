---
slug: "uebersicht-und-einstellungen"
language: "de"
title: "So verwaltest Du Deinen TeamSpeak-Server im Dashboard"
description: "Status, Adresse und Server Baum Deines TeamSpeak-Servers ansehen, ihn starten und stoppen und Servername, Willkommensnachricht und Sicherheitsstufe ändern"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Übersicht und Einstellungen"
sort: 1
related: ["teamspeak/create-privilege-key", "teamspeak/create-and-restore-backups", "teamspeak/serverquery-login", "domains/connect-server-to-domain"]
---

In der **Verwaltung** Deines TeamSpeak-Servers siehst Du auf einen Blick, ob Dein Server läuft, unter welcher Adresse er erreichbar ist und wer gerade verbunden ist. Von hier aus startest und stoppst Du den Server, änderst seinen Namen und seine Willkommensnachricht und siehst Dir an, wie viele Nutzer im Laufe der Zeit online waren.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:14](https://www.youtube.com/watch?v=HBYagU8C3Xk&t=14s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HBYagU8C3Xk

## Verwaltung öffnen

1. **Dashboard öffnen**\
   Melde Dich an und öffne das Dashboard.

2. **TeamSpeak-Server auswählen**\
   Wechsle bei Bedarf zum Tab **TeamSpeak** und klicke in der Liste auf Deinen TeamSpeak-Server. Es öffnet sich die Verwaltung mit der Seite **Übersicht**.

In der linken Seitenleiste findest Du unter **Verwaltung** alle Bereiche Deines Servers: **Übersicht**, **Einstellungen**, **Geplante Aufgaben**, **Backups**, **Tokens**, **Bans** und **Metriken**. Ist ein Eintrag ausgegraut, fehlt Dir in Deinem Team das passende Recht (siehe [Teamrechte](#teamrechte)).

## Die Übersicht

### Server Informationen

Die Box **Server Informationen** zeigt die wichtigsten Daten Deines Servers:

| Zeile | Bedeutung |
| --- | --- |
| **Status** | Ob Dein Server gerade läuft (**Läuft**), startet (**Startet**), stoppt (**Stoppt**) oder aus ist (**Offline**). |
| **Laufzeit** | Wie lange der Server schon ohne Unterbrechung läuft. Ist er aus, steht sie auf null. |
| **Clients Online** | Wie viele Nutzer gerade verbunden sind und wie viele Slots Du insgesamt hast, z.B. `3 / 25`. Verbindungen über ServerQuery zählen nicht mit. |
| **IP-Adresse** | Die Adresse mit Port, mit der Du Dich im TeamSpeak-Client verbindest, z.B. `169.254.169.254:9987`. Ein Klick kopiert sie. |
| **Query Port** | Der Port für den ServerQuery-Zugang, z.B. für Tools wie YaTQA. Ein Klick kopiert ihn. |
| **Version** | Die TeamSpeak-Version, die auf Deinem Server läuft. |
| **Standort** | Das Rechenzentrum, in dem Dein Server steht. |
| **Läuft ab** | Wann Deine gebuchte Laufzeit endet. Ein Klick öffnet den Dialog zum Verlängern. |

![Box „Server Informationen“ eines laufenden TeamSpeak-Servers mit markiertem Status „Läuft“ (1) und der IP-Adresse mit Port (2)](images/01-server-informationen.webp)

Darunter siehst Du, ob die automatische Verlängerung aktiv ist. Wie Verlängern funktioniert, erfährst Du unter [Services verlängern](/tutorials/general/billing/renew-services).

> [!TIP]
> Die Adresse findest Du auch oben in der Kopfzeile unter dem Servernamen. Ein Klick darauf kopiert sie ebenfalls. Wie Du einen ServerQuery-Zugang anlegst, erfährst Du unter [ServerQuery Login](/tutorials/teamspeak/serverquery-login).

### Ressourcennutzung

Die Box **Ressourcennutzung** zeigt, wie viele **Slots** gerade belegt sind und wie viele **Backups** Du schon angelegt hast. Ein Slot ist ein Platz für einen gleichzeitig verbundenen Nutzer. Über **Ressourcen ändern** buchst Du mehr Slots oder Backup-Plätze dazu. Mehr dazu unter [Upgrade oder Downgrade](/tutorials/general/billing/upgrade-or-downgrade).

### Server Baum

Der Server Baum zeigt in einer eigenen Box unter dem Namen Deines Servers die Channels und die Nutzer, die gerade darin sind, so wie im TeamSpeak-Client. Die Ansicht aktualisiert sich alle 30 Sekunden von selbst.

![Server Baum mit dem Servernamen, den Channels Lobby, Minecraft und AFK und den gerade verbundenen Nutzern](images/02-server-baum.webp)

Erscheint „Fehler beim Laden des TeamSpeak Viewers“, ist Dein Server gerade nicht erreichbar, z.B. weil er gestoppt ist.

## Server starten, stoppen und neu starten

Die Schaltflächen dafür findest Du rechts in der Kopfzeile Deines Servers.

1. **Server starten**\
   Ist Dein Server **Offline**, klicke auf **Starten**. Der Server startet sofort, der Status wechselt auf **Startet** und danach auf **Läuft**.

   ![Schaltflächen eines gestoppten TeamSpeak-Servers mit markierter Schaltfläche „Starten“ (1) und daneben „Aktionen“](images/03-server-starten.webp)

2. **Server stoppen**\
   Läuft Dein Server, klicke auf **Stoppen**. Es öffnet sich der Dialog **Stoppen bestätigen** mit dem Hinweis, dass alle aktuell verbundenen Nutzer getrennt werden. Klicke auf **Stoppen**, um den Server auszuschalten.

   ![Dialog „Stoppen bestätigen“ mit dem Hinweis, dass alle verbundenen Nutzer getrennt werden, und markierter Schaltfläche „Stoppen“ (1)](images/04-stoppen-bestaetigen.webp)

3. **Server neu starten**\
   Öffne das Dropdown **Aktionen** und wähle **Neustarten**, oder klicke in der Statusleiste oben auf das Neustart-Symbol. Bestätige im Dialog **Neustarten bestätigen** mit **Neustarten**. Der laufende Betrieb wird dabei kurz unterbrochen.

   ![Kopfzeile eines laufenden TeamSpeak-Servers mit geöffnetem Dropdown „Aktionen“ und markiertem Eintrag „Neustarten“ (1)](images/05-server-neu-starten.webp)

> [!TIP]
> Hältst Du beim Klicken die Umschalttaste (SHIFT) gedrückt, wird die Aktion ohne Rückfrage ausgeführt.

Die Schaltflächen sind gesperrt, wenn Dein Server abgelaufen oder gesperrt ist, wenn auf dem Hostsystem gerade eine Wartung läuft (der Status zeigt dann **Wartung**) oder wenn Dir das Recht **Starten & Stoppen** fehlt.

## Einstellungen ändern

Unter **Einstellungen** änderst Du, wie sich Dein Server im TeamSpeak-Client zeigt. Die Änderungen gelten sofort, ein Neustart ist nicht nötig.

1. **Einstellungen öffnen**\
   Klicke in der linken Seitenleiste auf **Einstellungen**. Die aktuellen Werte werden direkt von Deinem Server geladen.

2. **Werte anpassen**\
   Ändere in der Box **Server Einstellungen** die gewünschten Felder (siehe Tabelle unten).

3. **Speichern**\
   Klicke auf **Speichern**. Du erhältst die Meldung „Deine Einstellungen wurden gespeichert.“

   ![Box „Server Einstellungen“ mit Servername, Willkommensnachricht und Sicherheitsstufe 25 und markierter Schaltfläche „Speichern“ (1)](images/06-einstellungen-speichern.webp)

| Feld | Bedeutung |
| --- | --- |
| **Servername** | Der Name, den Nutzer im TeamSpeak-Client sehen. Pflichtfeld, 3 bis 64 Zeichen. |
| **Willkommensnachricht** | Die Nachricht, die Nutzer beim Verbinden sehen. Optional, bis zu 1024 Zeichen. |
| **Sicherheitsstufe** | Die Stufe, die die Identität eines Nutzers mindestens haben muss, damit er sich verbinden kann. Erlaubt sind Werte von 8 bis 100. Je höher der Wert, desto höher muss die Stufe der Identität sein. |

> [!WARNING]
> Sind Servername und Willkommensnachricht nach dem Laden leer und steht die Sicherheitsstufe auf `8`, konnte Dein Server die aktuellen Werte gerade nicht liefern, z.B. weil er gestoppt ist. Speichere dann nichts, sonst überschreibst Du Deine Willkommensnachricht und setzt die Sicherheitsstufe zurück. Starte den Server und öffne die Seite erneut.

Ein Serverpasswort und die Anzahl der Slots stellst Du auf dieser Seite nicht ein. Mehr Slots buchst Du über **Ressourcen ändern**.

Der Name, unter dem Dein Server im Dashboard steht, ist davon unabhängig. Du änderst ihn über **Aktionen** → **Anzeigename ändern**. Im TeamSpeak-Client ändert sich dadurch nichts.

## Metriken ansehen

Unter **Metriken** siehst Du den Verlauf Deines Servers als Diagramme:

| Diagramm | Was es zeigt |
| --- | --- |
| **Nutzer online** | Wie viele Nutzer mit Deinem Server verbunden waren. |
| **Datenverkehr** | Wie viele Daten Dein Server empfängt (**Eingehend**) und verschickt (**Ausgehend**), in MiB/s. |

Oben wählst Du den Zeitraum (**Stunde**, **Tag**, **Woche**, **Monat**, **Jahr**) und ob Du den Durchschnitt (**Ø**), den Höchstwert (**Max**) oder den Tiefstwert (**Min**) sehen möchtest.

![Kopf der Seite „Metriken“ mit den Zeiträumen Stunde bis Jahr mit gewähltem „Tag“ (1) und Ø, Max und Min mit gewähltem „Ø“ (2)](images/07-metriken-zeitraum.webp)

## Weitere Aktionen

Im Dropdown **Aktionen** rechts in der Kopfzeile findest Du außerdem:

| Aktion | Beschreibung |
| --- | --- |
| **Neu installieren** | Setzt Deinen Server komplett zurück. Alle Channels, Gruppen und Einstellungen gehen verloren. Siehe [TeamSpeak-Server neu installieren](/tutorials/teamspeak/reinstall-server). |
| **Ressourcen ändern** | Mehr oder weniger Slots oder Backup-Plätze buchen. |
| **Addons** | Erscheint nur, wenn es für Dein Paket Addons gibt. |
| **Server übertragen** | Den Server an ein anderes Team oder einen anderen Nutzer abgeben. Siehe [Services übertragen](/tutorials/general/teams/transfer-services). |
| **Anzeigename ändern** | Den Namen ändern, unter dem der Server im Dashboard steht. |

Die Schaltfläche **Verlängern** findest Du in der Statusleiste oben rechts.

## Teamrechte

Verwaltest Du den Server in einem Team, legt der Inhaber des Teams fest, wer was darf. Für TeamSpeak gibt es diese Rechte:

| Recht | Erlaubt |
| --- | --- |
| **Server öffnen** | Die Verwaltung des Servers öffnen. Ohne dieses Recht steht der Server in der Liste, lässt sich aber nicht öffnen. |
| **Starten & Stoppen** | Den Server starten, stoppen und neu starten. |
| **TeamSpeak-Einstellungen** | Die Seite **Einstellungen** nutzen. |
| **Anzeigename ändern** | Den Namen im Dashboard ändern. |
| **Backups** | Backups erstellen, wiederherstellen und löschen. |
| **Berechtigungsschlüssel (Tokens)** | Tokens erstellen und löschen, auch für Admin-Rechte. |
| **Sperren (Bans)** | Bans ansehen und aufheben. |
| **Metriken** | Die Metriken ansehen. |
| **Geplante Aufgaben** | [Geplante Aufgaben einrichten](/tutorials/teamspeak/set-up-scheduled-tasks). |
| **Server neu installieren** | Den Server neu installieren. |
| **Addons verwalten** | Addons hinzufügen oder entfernen. Nur der Team-Inhaber. |

**Ressourcen ändern**, **Server übertragen** und **Server & Domains verlängern** sind ebenfalls dem Team-Inhaber vorbehalten. Wie Du Rollen vergibst, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Abgelaufener oder gesperrter Server

- **Abgelaufen**\
  Ist Deine Laufzeit abgelaufen, öffnet sich beim Aufruf der Verwaltung automatisch der Dialog zum Verlängern. Die Unterseiten wie **Einstellungen** oder **Backups** leiten Dich zur **Übersicht** zurück, und Du kannst den Server weder starten noch neu installieren, bis Du ihn verlängert hast. Was danach passiert, erfährst Du unter [Ablauf und Löschung](/tutorials/general/billing/expiry-and-deletion).
- **Gesperrt**\
  Hat unser Team Deinen Server gesperrt, siehst Du oben einen Hinweis. Solange die Sperre besteht, kannst Du ihn nicht starten und nichts daran ändern. Melde Dich in diesem Fall beim Support.

> [!TIP]
> Als Nächstes solltest Du Dir Admin-Rechte auf Deinem Server holen. Wie das geht, erfährst Du unter [Admin-Rechte per Token vergeben](/tutorials/teamspeak/create-privilege-key). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
