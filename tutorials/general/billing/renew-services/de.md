---
slug: "server-verlaengern"
language: "de"
title: "So verlängerst Du Deinen Server manuell oder automatisch"
description: "Gameserver, Rootserver und TeamSpeak-Server einmalig verlängern oder die automatische Verlängerung einrichten und wieder ausschalten"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server verlängern"
sort: 7
related: ["general/billing/expiry-and-deletion", "general/billing/upgrade-or-downgrade", "general/billing/manage-payment-methods", "general/billing/top-up-balance"]
---

Bei EmeraldHost bezahlst Du im Voraus (Prepaid): Dein Server läuft bis zu seinem Ablaufdatum und wird danach deaktiviert, wenn Du ihn nicht verlängerst. Mit **Verlängern** zahlst Du einmalig eine neue Laufzeit. Schaltest Du die **Automatische Verlängerung** ein, kümmern wir uns kurz vor dem Ablauf selbst darum. Beides funktioniert für Gameserver, Rootserver und TeamSpeak-Server gleich.

> [!NOTE]
> Domains verlängerst Du über ihre eigene Verwaltung. Wie das geht, erfährst Du unter [Domain verlängern](/tutorials/domains/renew-domain).

## Voraussetzungen

- Du bist Inhaber des Teams, dem der Server gehört. Verlängerungen kosten Geld, deshalb darf nur der Team-Inhaber sie auslösen. Andere Mitglieder sehen im Dialog stattdessen den Hinweis „Nur der Team-Inhaber kann das“. Mehr dazu unter [Rollen und Berechtigungen verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- Es handelt sich nicht um einen Test-Server. Einen Test-Server verlängerst Du nicht, Du wandelst ihn in einen normalen Server um. Wie das geht, steht unter [Test-Server kostenlos starten und umwandeln](/tutorials/general/billing/trial-server).

## Ablaufdatum prüfen

Öffne die Verwaltung Deines Servers. In der **Übersicht** siehst Du in der Box **Server Informationen** unter **Läuft ab**, wie lange Dein Server noch läuft.

![Box „Server Informationen“ eines Gameservers mit markierter Zeile „Läuft ab“](images/01-ablaufdatum-pruefen.webp)

Zusätzlich erinnern wir Dich vor dem Ablauf per Benachrichtigung. Welche Benachrichtigungen Du bekommst, legst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications) fest.

## Server manuell verlängern

Den Dialog **Server verlängern** erreichst Du auf zwei Wegen:

- Klicke in der Verwaltung Deines Servers oben auf **Verlängern**.
- Öffne in der linken Seitenleiste das **Dashboard**, öffne bei Deinem Server das Menü mit den drei Punkten und wähle **Verlängern**.

1. **Dialog öffnen**\
   Öffne den Dialog **Server verlängern** über einen der beiden Wege. Du landest im Schritt **Laufzeit**.

   ![Kopfzeile der Gameserver-Verwaltung mit markiertem Button „Verlängern“](images/02-verlaengern-oeffnen.webp)

2. **Laufzeit wählen**\
   Wähle, um wie viele Tage Du verlängern möchtest. Vorausgewählt ist die Standardlaufzeit Deines Produkts. Welche Laufzeiten es gibt, hängt vom Produkt ab. Gibt es für eine längere Laufzeit einen Rabatt, steht er als Prozentwert direkt an der Laufzeit. Läuft gerade eine Verlängerungsaktion, siehst Du über den Laufzeiten einen Hinweis mit den Details. Klicke auf **Weiter**.

   Ist Dein Gameserver oder TeamSpeak-Server schon abgelaufen, steht in diesem Schritt unter den Laufzeiten zusätzlich der Bereich **Konfiguration** mit der Karte **Konfiguration vor dem Verlängern anpassen**. Ist ihr Schalter aus (so ist er beim Öffnen eingestellt), verlängerst Du Deinen Server unverändert. Klickst Du auf die Karte und schaltest ihn ein, kommt der Schritt **Konfiguration** dazu: Dort wählst Du die Ressourcen, mit denen Dein Server reaktiviert wird, und siehst unter **Neuer Monatspreis**, was Dein Server danach im Monat kostet. Ändere dort mindestens eine Ressource oder schalte die Karte wieder aus und verlängere unverändert. Für eine größere Konfiguration brauchst Du eine Mindestlaufzeit. Ist die gewählte Laufzeit kürzer, zeigt der Schritt einen Hinweis und Du wählst im ersten Schritt eine längere Laufzeit. Der Schritt zeigt außerdem, ob Dein Guthaben für die Auswahl reicht. Den Rest bezahlst Du im nächsten Schritt.

   ![Dialog „Server verlängern“ im Schritt „Laufzeit“ mit den Laufzeiten (1) und dem Button „Weiter“ (2)](images/03-laufzeit-waehlen.webp)

3. **Zahlungsmethode wählen**\
   Im Schritt **Zahlungsmethode** legst Du fest, wie Du bezahlst. Mit **Verwende Dein verfügbares Guthaben zur Zahlung** wird zuerst Dein Guthaben verwendet. Reicht es nicht, bezahlst Du den Rest mit einer Zahlungsmethode aus **Gespeicherte Zahlungsmethoden** oder unter **Zahlungsmethode auswählen**. Zeigt der Schritt den Hinweis, dass wir für die Rechnung Deinen vollständigen Namen und Deine Anschrift brauchen, klicke auf **Zahlungsdaten vervollständigen** und speichere Deine Angaben. Erst danach geht es weiter. Klicke auf **Weiter**.

   ![Dialog „Server verlängern“ im Schritt „Zahlungsmethode“ mit der Option „Verwende Dein verfügbares Guthaben zur Zahlung“ (1), der gespeicherten Kreditkarte unter „Gespeicherte Zahlungsmethoden“ (2) und dem Button „Weiter“ (3)](images/04-zahlungsmethode-waehlen.webp)

4. **Übersicht prüfen**\
   Im Schritt **Übersicht** siehst Du **Aktuelles Ablaufdatum**, **Neues Ablaufdatum**, die gewählte Zahlungsmethode und den **Gesamtbetrag**. Der Hinweis „Einmalige Zahlung, keine automatische Verlängerung“ bedeutet: Diese Verlängerung schaltet die automatische Verlängerung nicht ein.

   ![Dialog „Server verlängern“ im Schritt „Übersicht“ mit aktuellem und neuem Ablaufdatum und der gewählten Zahlungsmethode (1), darunter der Gesamtbetrag, und dem Button „Verlängern“ (2)](images/05-uebersicht-pruefen.webp)

5. **Verlängerung abschließen**\
   Klicke auf **Verlängern**. Bezahlst Du nicht komplett mit Guthaben, leiten wir Dich zu unserem Zahlungsdienstleister weiter. Sobald die Zahlung eingegangen ist, gilt das neue Ablaufdatum.

> [!IMPORTANT]
> Die neue Laufzeit wird immer an das bisherige Ablaufdatum angehängt, auch wenn Dein Server schon abgelaufen ist. Die Tage zwischen Ablauf und Verlängerung zählen also zur neuen Laufzeit. Was nach dem Ablauf passiert, erfährst Du unter [Was passiert, wenn ein Server abläuft?](/tutorials/general/billing/expiry-and-deletion).

Hast Du den Bezahlvorgang verlassen, ohne zu bezahlen, oder ist eine Lastschrift noch unterwegs, zeigt Dein Server „Zahlung für Deine Bestellung noch nicht abgeschlossen“. Wie Du sie fortsetzt oder abbrichst, steht unter [Offene Zahlung fortsetzen oder abbrechen](/tutorials/general/billing/resume-or-cancel-open-payment).

## Verlängerungsaktionen

Läuft für Dein Produkt gerade eine Verlängerungsaktion, siehst Du das im Dialog **Server verlängern** an drei Stellen:

- Über den Laufzeiten steht ein Hinweis mit den Details der Aktion. Hat die Aktion ein Enddatum, läuft dort ein Countdown mit.
- Laufzeiten, für die die Aktion gilt, tragen ein eigenes Abzeichen.
- Im Schritt **Übersicht** erscheint unter dem Preis eine zusätzliche Zeile.

Eine Aktion wirkt auf eine von zwei Arten:

| Zeile in der Übersicht | Was sie bewirkt |
| --- | --- |
| **Aktionsrabatt** mit einem Minusbetrag | Die Verlängerung wird günstiger. |
| **Geschenkte Laufzeit** mit „+… Tage“ | Der Preis bleibt, dafür bekommst Du zusätzliche Tage geschenkt. Sie sind im **Neues Ablaufdatum** schon eingerechnet. |

Solange eine Aktion läuft, kann sie den üblichen Rabatt für längere Laufzeiten ersetzen. Die Laufzeiten zeigen dann keinen Prozentwert. Endet die Aktion, während der Dialog offen ist, verschwinden Hinweis und Abzeichen.

## Automatische Verlängerung einrichten

Mit der automatischen Verlängerung verlängern wir Deinen Server kurz vor dem Ablauf selbst. So funktioniert sie:

- **Laufzeit:** Verlängert wird immer um die Standardlaufzeit Deines Produkts.
- **Zeitpunkt:** Die erste Abbuchung versuchen wir einige Tage vor dem Ablauf, bei Problemen folgen weitere Versuche bis kurz vor dem Ablaufdatum. Schaltest Du sie ein, wenn dieser Zeitraum schon begonnen hat, verlängern wir sofort.
- **Bezahlung:** Belastet wird die Standard-Zahlungsmethode des Team-Inhabers bei unserem Zahlungsdienstleister (ein sogenanntes Mandat). Gibt es keine, die wir automatisch belasten dürfen, verlängern wir über das Guthaben des Team-Inhabers, sofern es für den ganzen Betrag reicht.

1. **Dialog öffnen**\
   Öffne die **Übersicht** Deines Servers. Solange die automatische Verlängerung aus ist, zeigt die Box **Automatische Verlängerung** den Status **Inaktiv** und „Dein Server wird nicht automatisch verlängert“. Klicke auf die Box. Es öffnet sich der Dialog **Automatische Verlängerung**.

   ![Box „Automatische Verlängerung“ in der Übersicht mit dem Status „Inaktiv“](images/07-automatische-verlaengerung-oeffnen.webp)

2. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode** eine gespeicherte Zahlungsmethode aus. Hast Du noch keine passende, klicke auf **Neue Zahlungsmethode hinzufügen** (ohne gespeicherte Zahlungsmethode siehst Du die Auswahl direkt), wähle unter **Wähle eine Zahlungsmethode** eine Zahlungsart und klicke auf **Weiter zur Einrichtung**. Die Einrichtung beim Zahlungsdienstleister öffnet sich in einem eigenen Fenster. Erlaube Pop-ups, falls Dein Browser es blockiert. Sobald sie bestätigt ist, geht es im Dialog weiter. Die gewählte Zahlungsmethode wird dabei Deine Standard-Zahlungsmethode. Mit ihr verlängern wir alle Deine Server und Domains, bei denen die automatische Verlängerung aktiv ist.

   ![Dialog „Automatische Verlängerung“ im Schritt „Zahlungsmethode“ mit der gewählten gespeicherten Kreditkarte (1), dem Button „Neue Zahlungsmethode hinzufügen“ (2) und dem Button „Weiter“ (3)](images/07-automatische-verlaengerung-zahlungsmethode.webp)

   > [!NOTE]
   > Je nach Zahlungsart wird bei der Einrichtung ein kleiner Verifizierungsbetrag abgebucht. Den Betrag zeigt Dir der Dialog vorher an, und wir schreiben ihn Deinem Guthaben gut.

3. **Übersicht prüfen**\
   Im Schritt **Übersicht** siehst Du, in welchem Zeitraum abgebucht wird, um wie viele Tage verlängert wird und den **Betrag pro Verlängerung**.

   ![Dialog „Automatische Verlängerung“ im Schritt „Übersicht“ mit Abbuchungszeitraum, aktuellem und neuem Ablauf, der Kreditkarte als Zahlungsmethode, dem „Betrag pro Verlängerung“ (1) und dem Button „Aktivieren“ (2)](images/08-automatische-verlaengerung-aktivieren.webp)

4. **Aktivieren**\
   Klicke auf **Aktivieren**. Die Box zeigt jetzt **Aktiv** und „Wird mit … verlängert“ mit der gewählten Zahlungsmethode.

> [!WARNING]
> Karten, die Du nur beim Bezahlen gespeichert hast, kann die automatische Verlängerung nicht nutzen. In der Liste Deiner Zahlungsmethoden tragen sie den Hinweis **Nur beim Bezahlen**. Ohne eine Zahlungsmethode für automatische Abbuchungen lässt sich die automatische Verlängerung nicht aktivieren. Ist Dein Standard-Mandat später eine solche Karte, versuchen wir die Verlängerung nur über Dein Guthaben. Mehr dazu unter [Zahlungsmethoden verwalten](/tutorials/general/billing/manage-payment-methods).

Die automatische Verlängerung gibt es nicht für Test-Server und nicht für Server, die bereits abgelaufen sind. Überträgst Du einen Server an ein anderes Team, wird sie ausgeschaltet.

## Zahlungsmethode wechseln oder automatische Verlängerung ausschalten

1. **Dialog öffnen**\
   Klicke in der **Übersicht** Deines Servers auf die Box **Automatische Verlängerung**.

2. **Zahlungsmethode wechseln**\
   Wähle eine andere Zahlungsmethode, prüfe die **Übersicht** und klicke auf **Änderungen speichern**. Es kann immer nur eine Zahlungsmethode für die automatische Verlängerung aktiv sein. Die gewählte Zahlungsmethode wird dabei Deine Standard-Zahlungsmethode. Mit ihr verlängern wir alle Deine Server und Domains, bei denen die automatische Verlängerung aktiv ist.

3. **Ausschalten**\
   Willst Du die automatische Verlängerung beenden, klicke unten links im Dialog auf **Automatische Verlängerung deaktivieren**. Dein Server läuft dann bis zu seinem Ablaufdatum weiter und wird nicht mehr automatisch verlängert.

Alle Server und Domains mit automatischer Verlängerung findest Du auch in Deinem Konto unter **Zahlungen** → **Zahlungsmethoden** im Bereich **Automatische Verlängerung**. Dort schaltest Du sie pro Produkt mit **Aktivieren** ein. Ist sie schon aktiv, öffnest Du sie mit **Verwalten** und kannst sie dort mit **Automatische Verlängerung deaktivieren** wieder ausschalten.

## Wenn die automatische Verlängerung fehlschlägt

Klappt die Abbuchung nicht, versuchen wir es in den nächsten Tagen noch zweimal. Schlägt auch der letzte Versuch fehl, schalten wir die automatische Verlängerung aus und schicken Dir eine E-Mail mit dem Betreff „Dein Server … konnte nicht automatisch verlängert werden“. Ist Deine Standard-Zahlungsmethode eine Karte, die nur beim Bezahlen nutzbar ist, bekommst Du diese E-Mail schon nach dem ersten Versuch.

Prüfe in diesem Fall Deine Zahlungsmethode und verlängere Deinen Server vor dem Ablaufdatum manuell, damit er ohne Unterbrechung weiterläuft.

## Fehlerbehebung

| Meldung | Was Du tun kannst |
| --- | --- |
| „Nur der Team-Inhaber kann das“ | Bitte den Inhaber des Teams, den Server zu verlängern. |
| „Du brauchst eine Zahlungsmethode, um die automatische Verlängerung zu aktivieren.“ | Füge im Dialog eine Zahlungsmethode hinzu und schließe die Einrichtung beim Zahlungsdienstleister ab. |
| „Diese Laufzeit passt nicht zu Deinem Produkt. Bitte wähle eine andere Laufzeit aus.“ | Schließe den Dialog, öffne ihn neu und wähle eine der angebotenen Laufzeiten. |
| „Für Deinen Server läuft gerade eine Verlängerung mit neuer Konfiguration. Sobald sie fertig ist, kannst Du wieder verlängern.“ | Warte, bis die laufende Verlängerung abgeschlossen ist, oder schließe ihre offene Zahlung ab. |
| „Dein Server wechselt gerade die Klasse. Sobald der Umzug fertig ist, kannst Du wieder verlängern.“ | Warte, bis der Klassenwechsel fertig ist, oder schließe seine offene Zahlung ab bzw. brich ihn ab. |

> [!TIP]
> Willst Du vor dem Verlängern mehr oder weniger Ressourcen, lies [Ressourcen ändern: Upgrade und Downgrade](/tutorials/general/billing/upgrade-or-downgrade). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
