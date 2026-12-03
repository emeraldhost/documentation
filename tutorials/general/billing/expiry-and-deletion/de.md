---
slug: "server-abgelaufen"
language: "de"
title: "Was passiert, wenn Dein Server abläuft?"
description: "Ablauf, Reaktivierungszeitraum und endgültige Löschung verstehen und einen abgelaufenen Server unverändert oder mit neuer Konfiguration verlängern"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Ablauf und Löschung"
sort: 9
related: ["general/billing/renew-services", "general/billing/upgrade-or-downgrade", "general/billing/trial-server", "domains/restore-expired-domain"]
---

Verlängerst Du Deinen Server nicht rechtzeitig, läuft er ab. Er wird dann deaktiviert, bleibt aber noch eine Weile erhalten, damit Du ihn mit allen Daten zurückholen kannst. Diese Zeit heißt **Reaktivierungszeitraum**. Erst danach löschen wir ihn endgültig. Hier erfährst Du, wie das abläuft und wie Du einen abgelaufenen Server rettest.

> [!TIP]
> Damit es gar nicht so weit kommt, kannst Du die automatische Verlängerung einschalten. Wie das geht, steht unter [Server verlängern](/tutorials/general/billing/renew-services).

## Der Ablauf im Überblick

| Zeitpunkt | Was passiert |
| --- | --- |
| Vor dem Ablaufdatum | Wir erinnern Dich mehrmals an den Ablauf. Du kannst jederzeit verlängern. |
| Am Ablaufdatum | Dein Server bekommt den Status **Abgelaufen** und wird deaktiviert. Die Verwaltungsfunktionen sind gesperrt, Verlängern geht weiterhin. |
| Reaktivierungszeitraum | Bei normalen Servern 7 Tage, bei Test-Servern 3 Tage. In dieser Zeit holst Du Deinen Server mit einer Verlängerung zurück. Vor der Löschung erinnern wir Dich mehrmals. |
| Nach dem Reaktivierungszeitraum | Dein Server wird endgültig gelöscht und verschwindet aus Deinem Dashboard. |

Welche Erinnerungen Du bekommst, stellst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications) ein.

## Woran Du einen abgelaufenen Server erkennst

- In Deinem **Dashboard** liegt über dem Server der Hinweis „Endgültige Löschung: noch …“ mit dem Satz „Verlängere jetzt, um Deine Daten zu behalten.“ und dem Button **Verlängern**. In der Tabellenansicht steht beim Server „Löschung: noch …“.
- Der Status zeigt **Abgelaufen**: „Der Server ist abgelaufen und nicht mehr verfügbar.“
- Öffnest Du die Verwaltung des Servers, öffnet sich der Dialog **Server verlängern** von selbst. Oben steht „Dein Server ist abgelaufen“, seit wann er abgelaufen ist und wie viel Zeit Du noch hast, um ihn zu reaktivieren. Solange der Server abgelaufen ist, lässt sich dieser Dialog nicht schließen.

![Kachel eines abgelaufenen Gameservers im Dashboard, markiert der Hinweis „Endgültige Löschung: noch …“ mit dem Button „Verlängern“](images/01-abgelaufener-server-im-dashboard.webp)

> [!NOTE]
> Bist Du nicht der Team-Inhaber, zeigt der Dialog „Nur der Team-Inhaber kann das“. Bitte dann den Inhaber des Teams, den Server zu verlängern.

## Abgelaufenen Server unverändert verlängern

1. **Dialog öffnen**\
   Öffne die Verwaltung Deines Servers. Der Dialog **Server verlängern** erscheint automatisch. Alternativ klickst Du im **Dashboard** auf dem Server auf **Verlängern**.

2. **Laufzeit wählen**\
   Wähle im Schritt **Laufzeit** die gewünschte Laufzeit. Bei einem Gameserver oder TeamSpeak-Server steht darunter im Bereich **Konfiguration** die Karte **Konfiguration vor dem Verlängern anpassen**. Lass ihren Schalter ausgeschaltet, so ist er beim Öffnen auch eingestellt. Klicke auf **Weiter**.

3. **Bezahlen**\
   Wähle im Schritt **Zahlungsmethode**, ob Du mit Guthaben oder einer Zahlungsmethode bezahlst, prüfe die **Übersicht** und klicke auf **Verlängern**.

4. **Warten, bis der Server wieder aktiv ist**\
   Sobald die Zahlung eingegangen ist, heben wir die Deaktivierung automatisch auf und Dein Server ist wieder verfügbar.

> [!IMPORTANT]
> Die neue Laufzeit beginnt nicht am Tag der Verlängerung, sondern am alten Ablaufdatum. Die Tage, die Dein Server abgelaufen war, zählen also zur neuen Laufzeit. Verlängere deshalb besser vor dem Ablauf.

Bleibt Dein Server nach der Verlängerung im Status **Gesperrt**, hat das einen anderen Grund als den Ablauf, z.B. eine offene Rückbuchung einer Zahlung. In dem Fall hilft Dir unser Support über ein [Support-Ticket](/tutorials/general/create-support-ticket).

## Mit neuer Konfiguration verlängern

War Dir der bisherige Preis zu hoch oder brauchst Du mehr Leistung, kannst Du einen abgelaufenen **Gameserver** oder **TeamSpeak-Server** direkt beim Verlängern mit anderen Ressourcen reaktivieren. Das geht auf der Serverseite und genauso im Dialog aus dem **Dashboard**. Bei Rootservern gibt es diese Möglichkeit nicht: Verlängere Deinen Rootserver unverändert und passe danach die Ressourcen an, siehe [Ressourcen ändern: Upgrade und Downgrade](/tutorials/general/billing/upgrade-or-downgrade).

1. **Schalter für die Konfiguration einschalten**\
   Wähle im Dialog **Server verlängern** im Schritt **Laufzeit** die gewünschte Laufzeit. Klicke darunter im Bereich **Konfiguration** auf die Karte **Konfiguration vor dem Verlängern anpassen**, sodass ihr Schalter eingeschaltet ist. Dadurch kommt der Schritt **Konfiguration** dazu. Öffnest Du den Dialog aus dem **Dashboard**, erscheint die Karte nach einem kurzen Moment. Klicke auf **Weiter**.

   ![Dialog „Server verlängern“ eines abgelaufenen Gameservers im Schritt „Laufzeit“, markiert die eingeschaltete Karte „Konfiguration vor dem Verlängern anpassen“ im Bereich „Konfiguration“ (1) und der Button „Weiter“ (2)](images/02-konfiguration-vor-dem-verlaengern-anpassen.webp)

2. **Ressourcen wählen**\
   Im neuen Schritt **Konfiguration** stellst Du die Ressourcen ein, mit denen Dein Server reaktiviert wird. Zur Auswahl stehen dieselben Optionen wie bei **Ressourcen ändern**, nur ohne Performance-Klasse. Unter **Neuer Monatspreis** siehst Du den neuen Preis und darunter den bisherigen. Ein Hinweis zeigt Dir, ob Dein Guthaben für diese Auswahl reicht. Klicke auf **Weiter**.

3. **Bezahlen**\
   Wähle im Schritt **Zahlungsmethode**, wie Du bezahlst.

4. **Übersicht prüfen und verlängern**\
   In der **Übersicht** siehst Du unter **Neue Konfiguration**, welche Werte sich ändern, und den alten und neuen Monatspreis. Klicke auf **Verlängern**.

Nach der Zahlung reaktivieren wir Deinen Server mit der neuen Konfiguration und dem neuen Ablaufdatum in einem Schritt. Der neue Monatspreis gilt danach auch für alle weiteren Verlängerungen und die automatische Verlängerung.

| Hinweis im Dialog | Was Du tun kannst |
| --- | --- |
| „Ändere mindestens eine Ressource oder verlängere Deinen Server unverändert.“ | Ändere einen Wert oder geh zurück zum Schritt **Laufzeit** und schalte **Konfiguration vor dem Verlängern anpassen** aus. |
| „Für eine größere Konfiguration brauchst Du mindestens … Tage Laufzeit. Wähle im ersten Schritt eine längere Laufzeit.“ | Geh zurück zum Schritt **Laufzeit** und wähle eine längere Laufzeit. |
| Hinweis auf eine noch offene Zahlung | Für Deinen Server ist noch eine Bestellung unbezahlt. Setze die Zahlung direkt im Dialog fort oder brich die Bestellung ab, siehe [Offene Zahlung fortsetzen oder abbrechen](/tutorials/general/billing/resume-or-cancel-open-payment). |
| „Die neue Konfiguration konnte auf Deinem Server nicht eingerichtet werden …“ | Dein Server bleibt abgelaufen und unverändert, unser Support ist informiert. Du kannst ihn jederzeit erneut verlängern. |

Auch beim Verkleinern gelten dieselben Grenzen wie bei **Ressourcen ändern**: Den Speicherplatz und die Plätze für Backups, Datenbanken und Instanzen kannst Du nicht unter das senken, was Dein Server gerade belegt.

## Endgültige Löschung

> [!CAUTION]
> Endet der Reaktivierungszeitraum, ohne dass Du verlängerst, wird Dein Server endgültig gelöscht. Danach lässt er sich im Dashboard nicht mehr verlängern oder zurückholen. Willst Du einen Server auslaufen lassen, sichere vorher alle Daten, die Du behalten möchtest, z.B. per [SFTP-Verbindung](/tutorials/gameserver/establish-sftp-connection).

Für Test-Server gilt ein eigener, kürzerer Reaktivierungszeitraum. Wie Du einen Test-Server vor der Löschung behältst, steht unter [Test-Server kostenlos starten und umwandeln](/tutorials/general/billing/trial-server). Domains haben einen eigenen Ablauf, siehe [Abgelaufene Domain wiederherstellen](/tutorials/domains/restore-expired-domain).

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
