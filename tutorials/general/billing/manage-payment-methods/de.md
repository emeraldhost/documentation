---
slug: "zahlungsmethoden-hinterlegen"
language: "de"
title: "So hinterlegst und verwaltest Du Deine Zahlungsmethoden"
description: "Zahlungsmethoden als Mandat hinterlegen, als Standard festlegen oder löschen und verstehen, was bei einer Rückbuchung passiert"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Zahlungsmethoden hinterlegen"
sort: 4
related: ["general/billing/renew-services", "general/billing/top-up-balance", "general/billing/order-a-server", "general/account/manage-profile-and-billing-details"]
---

Eine hinterlegte Zahlungsmethode heißt im Dashboard **Mandat**. Das ist Deine Erlaubnis, dass wir eine Zahlungsart wie PayPal, Kreditkarte oder Lastschrift über unseren Zahlungsdienstleister belasten dürfen, ohne dass Du Deine Daten jedes Mal neu eingibst. Du brauchst ein Mandat für die automatische Verlängerung und bezahlst damit Bestellungen und Aufladungen schneller.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:18](https://www.youtube.com/watch?v=_H234hyZNR0&t=78s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

> [!NOTE]
> Mandate gehören zu Deinem persönlichen Konto, nicht zu einem Team. Andere Teammitglieder sehen und nutzen Deine Zahlungsmethoden nicht.

## Zahlungsmethoden öffnen

1. **Konto öffnen**\
   Klicke in der Navigationsleiste auf Dein Profilbild und wähle **Konto**.

2. **Zahlungsmethoden öffnen**\
   Klicke in der Seitenleiste unter **Zahlungen** auf **Zahlungsmethoden**. Es öffnet sich die Seite **Gespeicherte Zahlungsmethoden** mit allen Mandaten.

Jede Karte zeigt die Art der Zahlungsmethode, z.B. **Kreditkarte**, **Lastschrift** oder **PayPal**, dazu die letzten Ziffern der Karte oder das Konto und bei Karten das Ablaufdatum unter **Gültig bis**. Dein Standard-Mandat steht oben und ist farbig hervorgehoben.

## Neue Zahlungsmethode hinterlegen

1. **Dialog öffnen**\
   Klicke auf **Neues Mandat**. Hast Du noch keine Zahlungsmethode hinterlegt, heißt der Button **Neues Mandat hinzufügen**. Es öffnet sich der Dialog **Neues Mandat erstellen**.

   ![Bereich „Zahlungsmethoden“ mit einer Kreditkarte als Standard-Mandat, einem PayPal-Mandat und markiertem Button „Neues Mandat“](images/01-neues-mandat-oeffnen.webp)

2. **Zahlungsart wählen**\
   Wähle die Zahlungsart, die Du hinterlegen möchtest. Unter der Auswahl steht, ob dafür ein kleiner Verifizierungsbetrag abgebucht wird und wie hoch er ist.

   ![Dialog „Neues Mandat erstellen“ mit der gewählten Zahlungsart PayPal (1), dem Hinweis zum Verifizierungsbetrag und dem Button „Mandat erstellen“ (2)](images/02-zahlungsart-waehlen.webp)

3. **Mandat erstellen**\
   Klicke auf **Mandat erstellen**. Es öffnet sich ein neues Fenster beim Zahlungsanbieter. Gib dort Deine Zahlungsdaten ein und bestätige.

4. **Bestätigung abwarten**\
   Danach erscheint das neue Mandat in der Liste. Solange der Zahlungsanbieter es noch prüft, trägt es den Hinweis **Ausstehend**.

Einen Verifizierungsbetrag schreiben wir Deinem Guthaben gut. In Deinen Transaktionen steht er als **Zahlung** mit dem Hinweis „Mandats-Verifizierung, als Guthaben gutgeschrieben“.

Du kannst bis zu 5 Zahlungsmethoden gleichzeitig hinterlegen, auch ausstehende zählen mit. Ab 5 blendet die Seite den Button **Neues Mandat** aus. Entferne zuerst eine Zahlungsmethode, um eine neue hinzuzufügen.

> [!TIP]
> Auch beim Bestellen, Aufladen und Verlängern kannst Du über **Zahlungsmethode hinzufügen** direkt ein neues Mandat anlegen. Die Einrichtung läuft dann in einem neuen Tab, das neue Mandat wird automatisch erkannt.

## Standard-Mandat festlegen

Das Standard-Mandat ist vorausgewählt, wenn Du bezahlst, und wird für automatische Verlängerungen belastet.

1. **Mandat wählen**\
   Suche auf der Seite **Gespeicherte Zahlungsmethoden** die Zahlungsmethode, die Du als Standard nutzen möchtest.

2. **Als Standard festlegen**\
   Klicke bei diesem Mandat auf **Als Standard festlegen**.

   ![PayPal-Mandat mit den Buttons „Als Standard festlegen“ (1) und „Löschen“ (2)](images/03-als-standard-festlegen-oder-loeschen.webp)

Den Button gibt es nur bei bestätigten Mandaten, die sich auch ohne Dich belasten lassen. Ein Mandat mit dem Hinweis **Nur beim Bezahlen** kannst Du nur selbst beim Bezahlen auswählen. Es ist „Nicht für automatische Verlängerungen nutzbar“ und kann deshalb nicht Standard werden.

## Zahlungsmethode löschen

1. **Löschen starten**\
   Klicke beim Mandat, das Du entfernen möchtest, auf **Löschen**. Es öffnet sich der Dialog **Mandat widerrufen**.

2. **Bestätigen**\
   Bestätige mit **Löschen**. Das Mandat wird beim Zahlungsanbieter widerrufen und verschwindet aus der Liste.

> [!WARNING]
> Löschst Du Dein Standard-Mandat, hast Du danach kein Standard-Mandat mehr. Bleibt ein anderes Mandat übrig, wird es nicht automatisch Standard: Die automatische Verlängerung bleibt an, wird aber nur noch über Dein Guthaben versucht. Lege deshalb gleich ein anderes Mandat mit **Als Standard festlegen** als Standard fest. Bleibt danach kein Mandat übrig, das sich automatisch belasten lässt (ein Mandat mit **Nur beim Bezahlen** zählt nicht), schalten wir die automatische Verlängerung für alle Server und Domains in den Teams aus, die Dir gehören. Denk dann rechtzeitig an die manuelle Verlängerung, sonst laufen Deine Server ab.

## Automatische Verlängerung im Blick behalten

Hast Du im aktuellen Team die Berechtigung **Server & Domains verlängern**, zeigt die Seite unter den Mandaten den Bereich **Automatische Verlängerung**. Dort siehst Du alle Server und Domains des Teams mit **Status**, **Ablaufdatum** und **Preis**. Mit **Aktivieren** schaltest Du die automatische Verlängerung ein, mit **Verwalten** änderst Du sie.

Fehlt ein passendes Standard-Mandat, zeigt die Seite eine Warnung wie **Kein Standard-Mandat hinterlegt**. Die Verlängerung wird dann laut Hinweis über Dein Guthaben versucht. Lege in diesem Fall ein Mandat an und setze es als Standard. Alles Weitere zur Verlängerung erklärt [Server verlängern](/tutorials/general/billing/renew-services).

## Wenn eine Kreditkarte bald abläuft

Läuft eine hinterlegte Kreditkarte in den nächsten 30 Tagen ab, erinnern wir Dich mit der Benachrichtigung „Deine Zahlungsmethode läuft bald ab“ im Dashboard und per E-Mail. Die Erinnerung gibt es nur für Kreditkarten und für jede Karte nur einmal. In Deinen Benachrichtigungseinstellungen heißt sie **Zahlungsmethode läuft ab**.

Damit spätere automatische Verlängerungen nicht fehlschlagen, hinterlege rechtzeitig eine neue Zahlungsmethode, wie oben unter **Neues Mandat** beschrieben, und lege sie mit **Als Standard festlegen** als Standard fest. So läuft die automatische Verlängerung Deiner Server und Domains ohne Unterbrechung weiter.

## Was bei einer Rückbuchung passiert

Eine Rückbuchung (Chargeback) entsteht, wenn Deine Bank oder Dein Zahlungsanbieter eine bereits geleistete Zahlung an Dich zurückholt, z.B. nach einem Widerspruch gegen eine Lastschrift. Das Geld ist damit nicht bei uns angekommen. Laut den Benachrichtigungen im Dashboard passiert dann Folgendes:

- Du bekommst die Benachrichtigung **Zahlung zurückgebucht** und eine E-Mail.
- Den zurückgebuchten Betrag können wir von Deinem Guthaben abziehen. Dein Guthaben kann dadurch auch im Minus stehen.
- Betroffene Server können gesperrt werden, bis die Rückbuchung geklärt ist. Die Benachrichtigung nennt, welche Dienste gesperrt sind.
- Eine Verlängerung hebt eine solche Sperre nicht auf, der Server bleibt gesperrt, bis die Rückbuchung geklärt ist.
- Sobald alles geklärt ist, geben wir alles wieder frei und Du bekommst die Benachrichtigung **Sperre wegen Rückbuchung aufgehoben**.

> [!IMPORTANT]
> War die Rückbuchung ein Versehen, melde Dich bitte über ein [Support-Ticket](/tutorials/general/create-support-ticket) bei unserem Support.

Unabhängig davon kann es vorkommen, dass eine Zahlungsart für Dein Konto nicht zur Verfügung steht. Dann erscheint z.B. „Für Dein Konto kannst Du gerade kein neues Zahlungsmittel hinterlegen. Bitte wende Dich an unseren Support.“ Auch in diesem Fall hilft Dir der Support weiter.

## Nächste Schritte

- [Server verlängern](/tutorials/general/billing/renew-services) und die automatische Verlängerung einrichten
- [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details)
- [Guthaben aufladen](/tutorials/general/billing/top-up-balance)
