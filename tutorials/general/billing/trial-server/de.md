---
slug: "test-server-starten-und-umwandeln"
language: "de"
title: "So startest Du einen kostenlosen Test-Server und wandelst ihn um"
description: "Einen Gameserver kostenlos testen, die Grenzen des Test-Servers kennen und ihn mit allen Daten in einen normalen Server umwandeln"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Test-Server starten und umwandeln"
sort: 11
related: ["general/billing/order-a-server", "general/billing/expiry-and-deletion", "general/billing/renew-services", "gameserver/establish-sftp-connection"]
---

Mit einem **Test-Server** probierst Du einen Gameserver für eine begrenzte Testzeit kostenlos aus, ohne Zahlungsdaten anzugeben. Der Test endet von selbst und kostet nichts. Gefällt Dir der Server, wandelst Du ihn in einen normalen Server um, und Deine Welten und Einstellungen bleiben erhalten.

## Voraussetzungen

- Du hast ein EmeraldHost-Konto und bist angemeldet. Wie das geht, steht unter [Konto erstellen und anmelden](/tutorials/general/account/create-account-and-sign-in).
- Deine E-Mail-Adresse ist bestätigt. Starten kannst Du den Test auch vorher, verwalten kannst Du den Server im Dashboard aber erst mit bestätigter Adresse.
- Du startest den Test-Server in einem Team, dessen Inhaber Du bist, z.B. in Deinem eigenen Team. Für andere Teams ist die Auswahl gesperrt.
- Test-Server gibt es nur für Gameserver.

## Test-Server starten

1. **Seite öffnen**\
   Öffne die Seite [Gameserver kostenlos testen](https://emeraldhost.de/de/gameserver-kostenlos-testen) und wähle Dein Spiel. Alternativ klickst Du auf der Seite eines Spiels auf **Kostenlos testen**.

2. **Freie Plätze prüfen**\
   Die Anzeige „… von … Plätzen frei“ zeigt, wie viele Test-Server gerade verfügbar sind. Sind alle belegt, steht dort „Gerade sind alle Test-Server belegt. Sobald einer frei wird, kannst Du sofort starten.“

3. **Standort und Team wählen**\
   Wähle den Standort, an dem Dein Server laufen soll, und das Team. Das Paket ist beim Test fest vorgegeben. Einige Regler kannst Du bis zu einer Grenze verschieben, andere Einstellungen stehen fest („Diese Einstellung steht beim Test fest. Sobald der Server Dir gehört, entscheidest Du selbst.“).

4. **Test starten**\
   In der **Bestellübersicht** siehst Du die Dauer der Testzeit. Die Plattform Deines Test-Servers steht dort als „Mittelklasse“. Erst beim Umwandeln wählst Du sie unter **Performance Booster** selbst, dort heißen die Kacheln „Standard“ und „Performance“. Klicke auf **Kostenlos testen**. Bist Du nicht angemeldet, steht dort **Anmelden**.

   ![Bestellübersicht eines Test-Servers mit der Plattform „Mittelklasse“, 24 Stunden Testzeit, Gesamtpreis 0,00 € und markiertem Button „Kostenlos testen“](images/04-test-starten.webp)

5. **Server öffnen**\
   Es erscheint „Dein Test-Server wird jetzt eingerichtet. Du findest ihn gleich in Deiner Übersicht.“ Öffne danach in der linken Seitenleiste das **Dashboard**, dort erscheint Dein Test-Server.

> [!NOTE]
> Die Zahl der Test-Server ist pro Konto und pro Netzwerk begrenzt. Wann der nächste Test möglich ist, zeigt Dir die Seite direkt an. Test-Server lassen sich außerdem nicht über VPN-, Proxy- oder Rechenzentrums-Verbindungen starten, wenn diese Sperre aktiv ist.

| Meldung | Bedeutung |
| --- | --- |
| „Du hast bereits einen Test-Server laufen. …“ | Erst wenn Dein laufender Test endet, kannst Du den nächsten starten. |
| „Dieses Spiel hast Du kürzlich getestet. Ein neuer Test ist ab … möglich.“ | Für dieses Spiel gilt eine Wartezeit. Du kannst ein anderes Spiel testen. |
| „Du hast Dein Test-Server-Kontingent aufgebraucht. Der nächste Test ist ab … möglich.“ | Dein Konto hat vorerst alle Tests genutzt. |
| „Aus Deinem Netzwerk wurden zuletzt zu viele Test-Server gestartet. …“ | Teilst Du Dir die Verbindung, z.B. in einer WG, schaltet Dich unser Support auf Anfrage frei. |
| „Test-Server lassen sich nicht über VPN-, Proxy- oder Rechenzentrums-Verbindungen starten. …“ | Wechsle in Dein normales Heim- oder Mobilfunknetz. |

## Was im Test-Server nicht enthalten ist

Ein Test-Server läuft auf derselben Hardware wie ein bezahlter Server. Einige Funktionen sind aber gesperrt und tragen den Hinweis „Im Test-Server nicht enthalten“:

| Gesperrt | Verfügbar nach dem Umwandeln |
| --- | --- |
| Backups und geplante Backups | Ja |
| Instanzen und Spielwechsel | Ja |
| Addons | Ja |
| Ressourcen ändern | Ja |
| Verlängern und automatische Verlängerung | Ja |
| Server an ein anderes Team übertragen | Ja |

## Wenn die Testzeit endet

Während des Tests zeigt Dein Server oben den Hinweis „Dein Test-Server läuft noch …“. Endet die Testzeit, stoppen wir den Server automatisch. Der Hinweis lautet dann „Deine Testzeit ist vorbei“.

Danach bewahren wir Deinen Test-Server noch 3 Tage auf. Im Dashboard liegt über dem Server der Hinweis „Deine Testzeit ist vorbei“ mit der verbleibenden Zeit bis zur Löschung und dem Button **Jetzt umwandeln**, in der Tabellenansicht steht „Löschung des Test-Servers: noch …“. In dieser Zeit kannst Du ihn weiterhin umwandeln. Danach löschen wir ihn endgültig mit allen Daten. Kosten entstehen Dir dabei keine, es gibt auch nichts zu kündigen.

## Test-Server in einen normalen Server umwandeln

Den Dialog **Test-Server umwandeln** öffnest Du auf mehreren Wegen:

- Klicke in der Verwaltung Deines Test-Servers oben auf **Jetzt umwandeln**.
- Öffne im **Dashboard** bei Deinem Test-Server das Menü mit den drei Punkten und wähle **Jetzt umwandeln**.
- Ist die Testzeit schon vorbei, öffnet sich der Dialog beim Aufruf der Verwaltung von selbst.

1. **Ausstattung wählen**\
   Wähle im Schritt **Ausstattung**, wie Dein Server ausgestattet sein soll, und darunter den **Standort**. Den Speicherplatz kannst Du nicht kleiner wählen, als Deine Dateien gerade belegen. Klicke auf **Weiter**.

   ![Dialog „Test-Server umwandeln“ im Schritt „Ausstattung“ mit der Schrittliste links und der gewählten Kachel „Standard“ (Aufpreis „Keiner“) unter „Performance Booster“ (1), daneben „Performance“ mit dem Aufpreis + 6,00 €](images/06-ausstattung-waehlen.webp)

2. **Laufzeit wählen**\
   Wähle im Schritt **Laufzeit**, wie lange Dein Server laufen soll. Die bezahlte Laufzeit beginnt, sobald Dein Server umgewandelt ist. Klicke auf **Weiter**.

   ![Dialog „Test-Server umwandeln“ im Schritt „Laufzeit“ mit den Laufzeiten von 10 bis 730 Tagen und der gewählten Laufzeit „30 Tage“ (1), unten der Button „Weiter“ (2)](images/07-laufzeit-waehlen.webp)

3. **Bezahlen**\
   Hast Du einen Gutscheincode, klicke im Schritt **Zahlungsmethode** auf **Hast Du einen Gutschein?**, trag ihn ein und klicke auf **Einlösen**. Wähle dann, ob Du mit Guthaben oder einer Zahlungsmethode bezahlst. Zeigt der Schritt den Hinweis, dass wir für die Rechnung Deinen vollständigen Namen und Deine Anschrift brauchen, klicke auf **Zahlungsdaten vervollständigen** und speichere Deine Angaben. Erst danach geht es weiter. Klicke auf **Weiter**.

   ![Dialog „Test-Server umwandeln“ im Schritt „Zahlungsmethode“ mit dem Link „Hast Du einen Gutschein?“, Guthaben, Kreditkarte und PayPal und der gewählten gespeicherten Kreditkarte (1), unten der Button „Weiter“ (2)](images/08-zahlungsmethode-waehlen.webp)

4. **Übersicht prüfen**\
   In der **Übersicht** siehst Du Deine Auswahl, unter **Läuft dann bis** das künftige Ablaufdatum und den **Gesamtbetrag**. Setze den Haken bei der Bestätigung unter der Übersicht, sonst bleibt der Button gesperrt. Was er bedeutet, erklärt die verlinkte Seite [Widerruf](https://emeraldhost.de/de/rechtliches/widerruf).

   ![Dialog „Test-Server umwandeln“ im Schritt „Übersicht“, nach unten gescrollt: „Läuft dann bis“ und die gespeicherte Kreditkarte, der Hinweis „Dein Server zieht dabei um“, der Gesamtbetrag 6,00 € (1), die angehakte Bestätigung zum Widerrufsrecht (2) und der freigegebene Button „Jetzt umwandeln“ (3)](images/09-uebersicht-pruefen.webp)

5. **Umwandeln**\
   Klicke auf **Jetzt umwandeln**. Bezahlst Du nicht komplett mit Guthaben, leiten wir Dich zu unserem Zahlungsdienstleister weiter.

> [!IMPORTANT]
> **Dein Server zieht dabei um**\
> Beim Umwandeln verschieben wir Deinen Server mit allen Dateien auf ein anderes Hostsystem. Er ist dabei kurz offline. Danach hat er eine neue Adresse (IP und Port), und auch die SFTP-Zugangsdaten sind neu. Gib Deinen Spielern die neue Adresse aus der Verwaltung weiter und trag die neuen Zugangsdaten in Deinem SFTP-Programm ein, siehe [SFTP-Verbindung herstellen](/tutorials/gameserver/establish-sftp-connection).

Umwandeln darf nur der Inhaber des Teams, dem der Test-Server gehört. Andere Mitglieder sehen im Dialog „Nur der Team-Inhaber kann das“.

Klappt die Umwandlung nicht, schreiben wir Dir den bezahlten Betrag als Guthaben gut und kümmern uns darum. Dein Server zeigt dann „Wir kümmern uns um Deine Umwandlung und melden uns bei Dir.“ Deine Daten bleiben so lange erhalten, eine neue Umwandlung kannst Du in dieser Zeit nicht starten.

Nach dem Umwandeln ist Dein Server ein ganz normaler Gameserver. Wie Du ihn später verlängerst, steht unter [Server verlängern](/tutorials/general/billing/renew-services).

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
