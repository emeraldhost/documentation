---
slug: "offene-zahlung-fortsetzen-oder-abbrechen"
language: "de"
title: "So setzt Du eine offene Zahlung fort oder brichst die Bestellung ab"
description: "Eine Bestellung mit dem Hinweis Zahlung offen fortsetzen, mit Guthaben oder einer anderen Zahlart bezahlen oder abbrechen"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Offene Zahlung fortsetzen"
sort: 5
related: ["general/billing/order-a-server", "general/billing/top-up-balance", "general/billing/renew-services", "general/billing/download-invoices"]
---

Verlässt Du den Zahlungsanbieter, bevor die Zahlung abgeschlossen ist, z.B. mit dem Zurück-Button bei PayPal, bleibt Deine Bestellung liegen. Sie wird erst ausgeführt, wenn das Geld bei uns eingegangen ist. Bis dahin zeigt das Dashboard den Hinweis **Zahlung offen** mit Buttons, mit denen Du die Zahlung fortsetzt oder die Bestellung abbrichst.

## Wann eine Zahlung offen bleibt

Eine offene Zahlung kann bei diesen Bestellungen entstehen:

- neue Bestellung eines Servers
- Verlängerung
- Ressourcen ändern
- Addons verwalten
- Instanz wechseln
- Klassenwechsel eines Gameservers
- Umwandlung eines Test-Servers

Automatische Verlängerungen betrifft das nicht, sie laufen ohne Bezahlseite. Auch Domain-Bestellungen haben einen eigenen Ablauf.

Eine Zahlung kann auch noch unterwegs sein, z.B. bei einer Lastschrift. Dann steht im Hinweis „Deine Zahlung wird gerade verarbeitet. Deine Bestellung wird ausgeführt, sobald sie eingegangen ist.“ In diesem Fall musst Du nichts tun.

## Wo Du den Hinweis findest

- **Neue Bestellung:** Im Dashboard trägt der neue Server in der Kachel- oder Listenansicht statt **Wird eingerichtet** den Hinweis **Zahlung offen**. In der Kachel stehen die Buttons direkt darunter. In der Listenansicht gibt es keine Buttons, wechsle dafür in die Kachelansicht.
- **Klassenwechsel:** Auch der Dialog **Klasse wechseln** zeigt den Hinweis mit den Buttons.
- **Gameserver:** In der Verwaltung des Servers steht oben der Hinweis „Zahlung für Deine Bestellung noch nicht abgeschlossen“. Beim Klassenwechsel heißt er „Zahlung für den Klassenwechsel noch nicht abgeschlossen“.
- **Abgelaufener Server:** Im Dialog zum Verlängern erscheint derselbe Hinweis, wenn eine frühere Verlängerung noch auf ihre Zahlung wartet.

## Zahlung fortsetzen

1. **Fortsetzen**\
   Klicke im Hinweis auf **Zahlung fortsetzen**. Ist die Zahlung beim Zahlungsanbieter noch offen, leiten wir Dich dorthin zurück.

   ![Kachel einer neuen Minecraft-Bestellung im Dashboard mit dem Hinweis „Zahlung offen“, darunter die Buttons „Zahlung fortsetzen“ und „Bestellung abbrechen“ (1)](images/01-zahlung-fortsetzen.webp)

2. **Zahlung abschließen**\
   Schließe die Zahlung beim Zahlungsanbieter ab. Danach wird Deine Bestellung ausgeführt.

Lässt sich die Zahlung nicht mehr fortsetzen, erscheint „Diese Zahlung lässt sich nicht mehr fortsetzen.“ Der Hinweis bietet Dir dann je nach Lage die folgenden Wege an.

## Mit Guthaben bezahlen

Diesen Button zeigt der Hinweis erst, nachdem **Zahlung fortsetzen** nicht mehr möglich war und Dein Guthaben den Preis deckt.

1. **Mit Guthaben bezahlen**\
   Klicke auf **Mit Guthaben bezahlen**. Es öffnet sich der Dialog **Mit Guthaben bezahlen?** mit dem Betrag, den wir abbuchen, und Deinem Guthaben danach.

   ![Hinweis „Zahlung für Deine Bestellung noch nicht abgeschlossen“ mit „Diese Zahlung lässt sich nicht mehr fortsetzen.“ und dem Button „Mit Guthaben bezahlen“ (1), daneben „Andere Zahlart wählen“ und „Bestellung abbrechen“](images/02-mit-guthaben-bezahlen.webp)

2. **Bestätigen**\
   Bestätige mit **Mit Guthaben bezahlen**. Die Bestellung wird sofort ausgeführt, die offene Zahlung wird abgebrochen. Kommt sie doch noch an, landet sie als Guthaben auf Deinem Konto.

   ![Dialog „Mit Guthaben bezahlen?“ mit dem Betrag von 12,00 €, der abgebucht wird, und dem Guthaben von 35,56 € danach, darunter der Button „Mit Guthaben bezahlen“ (1)](images/03-guthaben-bestaetigen.webp)

Reicht Dein Guthaben nicht, erscheint „Dein Guthaben reicht für diese Bestellung nicht aus.“ Wie Du Guthaben auflädst, erklärt [Guthaben aufladen](/tutorials/general/billing/top-up-balance).

## Andere Zahlart wählen

Auch diesen Button gibt es erst, nachdem **Zahlung fortsetzen** nicht mehr möglich war, und nur wenn sich die alte Zahlung noch schließen lässt.

1. **Andere Zahlart wählen**\
   Klicke auf **Andere Zahlart wählen**. Wir schließen die alte Zahlung und leiten Dich zu einer neuen Bezahlseite für dieselbe Bestellung weiter.

   ![Hinweis „Zahlung für Deine Bestellung noch nicht abgeschlossen“ mit „Diese Zahlung lässt sich nicht mehr fortsetzen. Wähl eine andere Zahlart …“ und dem Button „Andere Zahlart wählen“ (1), daneben „Bestellung abbrechen“](images/04-andere-zahlart-waehlen.webp)

2. **Neu bezahlen**\
   Bezahle dort mit einer anderen Zahlart. Der Preis Deiner Bestellung bleibt gleich.

Wird die erste Zahlung beim Zahlungsanbieter noch verarbeitet, lässt sie sich nicht ersetzen. Dann kannst Du mit Guthaben bezahlen, auf die erste Zahlung warten oder die Bestellung abbrechen.

## Bestellung abbrechen

1. **Abbrechen starten**\
   Klicke im Hinweis auf **Bestellung abbrechen**. Beim Klassenwechsel heißt der Button **Wechsel abbrechen**. Es öffnet sich der Dialog **Bestellung abbrechen?** (beim Klassenwechsel **Klassenwechsel abbrechen?**).

2. **Bestätigen**\
   Bestätige mit **Bestellung abbrechen** bzw. **Wechsel abbrechen**. Mit **Zurück** behältst Du die Bestellung. Brichst Du einen Klassenwechsel ab, bleibt Dein Server in seiner jetzigen Klasse.

   ![Dialog „Bestellung abbrechen?“ mit dem Hinweis, dass die Bestellung nicht ausgeführt wird, den Buttons „Zurück“ und „Bestellung abbrechen“ (1)](images/05-bestellung-abbrechen.webp)

> [!WARNING]
> Eine abgebrochene Bestellung lässt sich nicht wiederherstellen. Möchtest Du den Server doch haben, bestellst Du neu. Hast Du die Zahlung kurz vorher doch noch abgeschlossen, landet der Betrag als Guthaben auf Deinem Konto, die Bestellung wird trotzdem nicht ausgeführt.

## Wer die Buttons nutzen kann

Die Buttons siehst Du nur, wenn Du im Team die Berechtigung für den jeweiligen Vorgang hast:

| Vorgang | Berechtigung |
| --- | --- |
| Neue Bestellung | **Für das Team bestellen** |
| Verlängerung | **Server & Domains verlängern** |
| Ressourcen ändern, Klassenwechsel, Umwandlung eines Test-Servers | **Ressourcen ändern** |
| Addons verwalten | **Addons verwalten** |
| Instanz wechseln | **Spiel-Instanzen** |

Diese Berechtigungen gehören zu den kostenpflichtigen Rechten, die nur der Team-Inhaber hat. **Mit Guthaben bezahlen** kann außerdem nur das Teammitglied, über dessen Konto die Bestellung läuft, denn es wird dessen Guthaben belastet.

## Typische Meldungen

| Meldung | Bedeutung |
| --- | --- |
| „Zahlung abgebrochen, die Bestellung wurde nicht ausgeführt.“ | Du hast die Zahlung beim Zahlungsanbieter abgebrochen. Es wurde nichts ausgeführt. |
| „Die Bestellung wurde abgebrochen.“ | Du hast die Bestellung selbst abgebrochen. |
| „Deine Zahlung ist schon eingegangen, die Bestellung wird ausgeführt.“ | Die Zahlung ist inzwischen angekommen, Du musst nichts mehr tun. |
| „Gerade lässt sich die Zahlung nicht öffnen. Versuch es gleich noch einmal.“ | Der Zahlungsanbieter ist gerade nicht erreichbar. Versuch es kurz darauf erneut. |
| „Gerade wird an diesem Server etwas geändert. Versuch es in ein paar Sekunden noch einmal.“ | Am Server läuft gerade eine andere Änderung. Warte kurz. |

> [!NOTE]
> Solange für Deinen Server eine Zahlung offen ist, kannst Du ihn nicht mit geänderter Konfiguration verlängern. Schließ die Zahlung ab oder brich sie ab, dann geht es weiter.

## Nächste Schritte

- [Server bestellen](/tutorials/general/billing/order-a-server)
- [Guthaben aufladen](/tutorials/general/billing/top-up-balance)
- [Rechnungen und Belege herunterladen](/tutorials/general/billing/download-invoices)

Wenn Dein Geld abgebucht wurde, die Bestellung aber nicht ausgeführt wird, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
