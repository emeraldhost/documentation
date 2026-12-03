---
slug: "server-verlaengern"
language: "de"
title: "So verlängerst Du Deinen Gameserver"
description: "Gameserver manuell verlängern oder die automatische Verlängerung einrichten"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server verlängern"
sort: 21
related: ["general/billing/renew-services", "general/billing/expiry-and-deletion", "gameserver/change-performance-class", "gameserver/use-instances", "gameserver/set-up-scheduled-tasks"]
---

Damit Dein Gameserver weiterläuft, verlängerst Du seine Laufzeit rechtzeitig. Das geht entweder manuell über den Button **Verlängern** oder automatisch, sodass Du nicht mehr an den Ablauf denken musst. Alle Details zu Bezahlung, automatischer Verlängerung und Sonderfällen findest Du in der ausführlichen Anleitung [Server verlängern](/tutorials/general/billing/renew-services).

## Laufzeit prüfen

Öffne die Verwaltung Deines Servers. In der **Übersicht** siehst Du in der Box **Server Informationen** unter **Läuft ab**, wie lange Dein Server noch läuft.

## Verfügbare Laufzeiten

Welche Laufzeiten es für Deinen Server gibt, siehst Du im Dialog **Server verlängern**. Gibt es für eine längere Laufzeit einen Rabatt, steht er als Prozentwert direkt an der Laufzeit.

## Server manuell verlängern

1. **Verlängerung öffnen**\
   Öffne die Verwaltung Deines Servers und klicke oben auf **Verlängern**. Es öffnet sich der Dialog **Server verlängern**.

   ![Obere Leiste der Gameserver-Verwaltung mit markiertem Button „Verlängern“](images/01-verlaengern-oeffnen.webp)

2. **Laufzeit wählen**\
   Wähle im Schritt **Laufzeit** die gewünschte Verlängerungsdauer. Vorausgewählt ist die Standardlaufzeit Deines Spiels. Unten siehst Du den **Gesamtbetrag** für die gewählte Laufzeit.

   ![Dialog „Server verlängern“ im Schritt „Laufzeit“ mit den Laufzeiten von 10 bis 730 Tagen und ihren Rabatten (1), vorausgewählt 30 Tage, und dem Gesamtbetrag unten mittig (2)](images/02-laufzeit-waehlen.webp)

3. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode**, wie Du bezahlen möchtest.

4. **Übersicht prüfen**\
   Prüfe in der **Übersicht** Deine Auswahl und den **Gesamtbetrag** und klicke auf **Verlängern**.

> [!IMPORTANT]
> Die neue Laufzeit wird an das bisherige Ablaufdatum angehängt, auch wenn Dein Server schon abgelaufen ist. Was bei einem abgelaufenen Server passiert und wie Du ihn mit neuer Konfiguration verlängerst, erfährst Du unter [Was passiert, wenn ein Server abläuft?](/tutorials/general/billing/expiry-and-deletion).

> [!NOTE]
> Für einen Wechsel auf die Performance-Klasse braucht Dein Server noch mindestens 14 Tage Laufzeit. Ist die Restlaufzeit kürzer, verlängere Deinen Server zuerst. Mehr dazu unter [Performance-Klasse wechseln](/tutorials/gameserver/change-performance-class).

## Automatische Verlängerung einrichten

Mit der automatischen Verlängerung wird Dein Server kurz vor Ablauf automatisch um die Standardlaufzeit verlängert. Dafür hinterlegst Du eine Zahlungsmethode, die sicher bei unserem Zahlungsdienstleister gespeichert und kurz vor Ablauf belastet wird. Einrichten kann sie nur der Inhaber des Teams.

1. **Automatische Verlängerung öffnen**\
   Öffne die **Übersicht** Deines Servers. Solange Dein Server nicht automatisch verlängert wird, steht in der Box **Automatische Verlängerung** „Dein Server wird nicht automatisch verlängert“ mit dem Status **Inaktiv**. Klicke auf diese Box, um den Dialog **Automatische Verlängerung** zu öffnen.

   ![Karte „Server Informationen“ mit markierter Box „Automatische Verlängerung“: „Dein Server wird nicht automatisch verlängert“ und Status „Inaktiv“](images/03-automatische-verlaengerung-oeffnen.webp)

2. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode** eine gespeicherte Zahlungsmethode oder füge mit **Neue Zahlungsmethode hinzufügen** eine neue hinzu. Welche Zahlungsarten Dir zur Verfügung stehen, zeigt Dir der Dialog.

3. **Einrichtung starten**\
   Für eine neue Zahlungsmethode klickst Du auf **Weiter zur Einrichtung** und bestätigst sie beim Zahlungsdienstleister. Danach geht es im Dialog mit der **Übersicht** weiter.

4. **Aktivieren**\
   Prüfe in der **Übersicht** den Zeitraum der Abbuchung und den **Betrag pro Verlängerung** und klicke auf **Aktivieren**.

   ![Dialog „Automatische Verlängerung“ im Schritt „Übersicht“ mit Abbuchungszeitraum, aktuellem und neuem Ablauf, der Kreditkarte als Zahlungsmethode, dem „Betrag pro Verlängerung“ (1) und dem Button „Aktivieren“ (2)](images/04-automatische-verlaengerung-aktivieren.webp)

> [!NOTE]
> Je nach Zahlungsart wird ein Verifizierungsbetrag von bis zu 1,00 € abgebucht. Diesen Betrag schreiben wir Deinem Guthaben gut.
