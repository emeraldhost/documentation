---
slug: "upgrade-oder-downgrade"
language: "de"
title: "So änderst Du die Ressourcen Deines Servers mit einem Upgrade oder Downgrade"
description: "Ressourcen von Gameserver, Rootserver und TeamSpeak-Server ändern, Unterschied zahlen oder mit Laufzeit bezahlen und Gutschriften verstehen"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Upgrade oder Downgrade"
sort: 8
related: ["gameserver/change-resources", "gameserver/change-performance-class", "general/billing/renew-services", "general/billing/top-up-balance"]
---

Über **Ressourcen ändern** passt Du die Ausstattung eines laufenden Servers an. Mehr Ressourcen nennt man Upgrade, weniger Ressourcen Downgrade. Bei einem Upgrade zahlst Du nur den Unterschied für die restliche Laufzeit, bei einem Downgrade schreiben wir Dir den Unterschied als Guthaben gut. Das funktioniert für Gameserver, Rootserver und TeamSpeak-Server.

> [!TIP]
> Wie Du bei einem Gameserver Arbeitsspeicher, Speicherplatz und die Plätze für Backups, Datenbanken und Instanzen einstellst, zeigt Dir [Ressourcen ändern](/tutorials/gameserver/change-resources) Schritt für Schritt. Hier geht es um Preis, Bezahlung und Grenzen, die für alle Produkte gelten.

## Voraussetzungen

- Du bist **Inhaber des Teams**, dem der Server gehört. Eine Änderung der Ressourcen kann Kosten verursachen, deshalb darf nur der Team-Inhaber sie durchführen. Andere Mitglieder sehen im Dialog den Hinweis „Nur der Team-Inhaber kann das“.
- Dein Server ist nicht abgelaufen. Einen abgelaufenen Gameserver oder TeamSpeak-Server kannst Du beim Verlängern mit neuer Konfiguration reaktivieren, siehe [Was passiert, wenn ein Server abläuft?](/tutorials/general/billing/expiry-and-deletion).
- Es handelt sich nicht um einen Test-Server. Bei einem Test-Server wählst Du die Ausstattung beim [Umwandeln in einen normalen Server](/tutorials/general/billing/trial-server).
- Für diesen Server läuft gerade keine andere Ressourcen-Änderung, kein Klassenwechsel und keine Verlängerung mit neuer Konfiguration. Es geht immer nur eine Änderung zur selben Zeit.

## Ressourcen ändern öffnen

Den Dialog **Ressourcen ändern** erreichst Du bei allen drei Produkten über die Verwaltung Deines Servers:

![Box „Ressourcennutzung“ in der Übersicht eines Gameservers mit markiertem Link „Ressourcen ändern“](images/01-ressourcen-aendern-oeffnen.webp)

- Klicke in der Kopfzeile auf das Symbol **Ressourcen ändern**.
- Öffne in der Kopfzeile das Dropdown **Aktionen** und wähle **Ressourcen ändern**.
- Klicke in der **Übersicht** in der Box **Ressourcennutzung** auf **Ressourcen ändern**.

Bei einem Gameserver öffnen auch die Buttons **Backup-Plätze erweitern**, **Datenbank-Plätze erweitern** und **Instanz-Plätze erweitern** auf den jeweiligen Seiten den Dialog.

## Was Du ändern kannst

| Produkt | Was Du im Schritt Konfiguration einstellst |
| --- | --- |
| Gameserver | Arbeitsspeicher, Speicherplatz und die Plätze für Backups, Datenbanken und Instanzen, je nach Spiel |
| Rootserver | Paket oder einzelne Ressourcen, je nach Produkt. Bei Paketen siehst Du Dein **Aktuelles Paket** und wählst ein neues mit **Auswählen** |
| TeamSpeak-Server | Die Anzahl der Slots, also wie viele Nutzer gleichzeitig verbunden sein können |

Welche Stufen es gibt und was sie kosten, zeigt Dir der Dialog für Deinen Server an. Die Performance-Klasse eines Gameservers wechselst Du nicht hier, sondern über **Klasse wechseln**, siehe [Performance-Klasse wechseln](/tutorials/gameserver/change-performance-class). Erweiterungen wie zusätzliche CPU-Kerne buchst Du als Addon, beim Gameserver über **Addons verwalten**, beim Rootserver und TeamSpeak-Server über **Addons**.

## Upgrade durchführen

1. **Dialog öffnen**\
   Öffne **Ressourcen ändern**. Du landest im Schritt **Konfiguration**.

2. **Ressourcen erhöhen**\
   Stelle die gewünschten Werte ein. Unten im Dialog siehst Du unter **Zu zahlen** den Betrag für die restliche Laufzeit und unter **Monatlicher Preis** den neuen Monatspreis. Klicke auf **Weiter**.

   ![Schritt „Konfiguration“ im Dialog „Ressourcen ändern“ mit dem von 4 auf 8 GB erhöhten Arbeitsspeicher (1), darunter „Zu zahlen“ 12,00 € und „Monatlicher Preis“ 12,00 € (2) und dem Button „Weiter“ (3)](images/02-ressourcen-erhoehen.webp)

3. **Bezahlart wählen**\
   Im Schritt **Bezahlung** wählst Du zwischen zwei Möglichkeiten:

   | Option | Was passiert |
   | --- | --- |
   | **Unterschied jetzt zahlen** | Du zahlst einmal den Unterschied für die Tage, die Dein Server noch läuft. Das Ablaufdatum bleibt gleich. |
   | **Mit Laufzeit bezahlen** | Du zahlst nichts. Dafür läuft Dein Server kürzer, der Dialog nennt Dir das neue Ablaufdatum und wie viele Tage Du verlierst. |

   Bei **Unterschied jetzt zahlen** wählst Du darunter, ob Du mit Guthaben oder einer Zahlungsmethode bezahlst. Hast Du einen Gutscheincode für Upgrades, klicke auf **Hast Du einen Gutscheincode?**, trag ihn ein und klicke auf **Einlösen**. Zeigt der Schritt den Hinweis, dass wir für die Rechnung Deinen vollständigen Namen und Deine Anschrift brauchen, klicke auf **Zahlungsdaten vervollständigen** und speichere Deine Angaben. Erst danach geht es weiter. Klicke auf **Weiter**.

   ![Schritt „Bezahlung“ mit den Optionen „Unterschied jetzt zahlen“ für 12,00 € und „Mit Laufzeit bezahlen“ mit neuem Ablaufdatum und 30 Tagen weniger Laufzeit (1), dem Link „Hast Du einen Gutscheincode?“ und darunter Guthaben und Zahlungsarten (2)](images/03-bezahlart-waehlen.webp)

4. **Übersicht prüfen**\
   Im Schritt **Übersicht** vergleichst Du **Aktueller Monatspreis** und **Neuer Monatspreis** und siehst die **Zahlungsmethode** und den Betrag unter **Heute zu zahlen**.

   ![Schritt „Übersicht“ mit „Aktueller Monatspreis“ 6,00 € und „Neuer Monatspreis“ 12,00 € (1), der Zahlungsmethode Guthaben, dem Betrag unter „Heute zu zahlen“ (2) und dem Button „Ressourcen ändern“ (3)](images/04-uebersicht-pruefen.webp)

5. **Änderung bestätigen**\
   Klicke auf **Ressourcen ändern**. Bezahlst Du nicht komplett mit Guthaben, leiten wir Dich zu unserem Zahlungsdienstleister weiter. Danach erscheint „Deine Ressourcen-Änderung ist gestartet. Wir stellen Deinen Server jetzt um.“

> [!NOTE]
> Für ein Upgrade braucht Dein Server noch eine Mindest-Restlaufzeit. Ist sie zu kurz, zeigt der Dialog **Bitte erst verlängern** mit der Anzahl der nötigen Tage und dem Button **Server verlängern**. Verlängere dann zuerst, siehe [Server verlängern](/tutorials/general/billing/renew-services). Dieselbe Grenze gilt bei **Mit Laufzeit bezahlen**: Bleibt danach zu wenig Laufzeit übrig, steht dort „Geht hier nicht“.

Einen Gutscheincode kannst Du nur einlösen, wenn Du etwas bezahlst, also nicht zusammen mit **Mit Laufzeit bezahlen**. Gilt ein Code nicht für Ressourcen-Änderungen, meldet der Dialog „Dieser Gutscheincode gilt nicht für diese Änderung.“

## Downgrade durchführen

1. **Dialog öffnen**\
   Öffne **Ressourcen ändern**. Du landest im Schritt **Konfiguration**.

2. **Ressourcen senken**\
   Stelle die niedrigeren Werte ein. Unten im Dialog siehst Du unter **Gutschrift** den Betrag, den Du für die restliche Laufzeit zurückbekommst. Klicke auf **Weiter**.

3. **Übersicht prüfen**\
   Ein Downgrade braucht keinen Schritt **Bezahlung**. In der **Übersicht** steht „Den Unterschied schreiben wir Deinem Guthaben sofort gut“.

4. **Änderung bestätigen**\
   Klicke auf **Ressourcen ändern**.

> [!IMPORTANT]
> Die Gutschrift landet als Guthaben in Deinem Konto, nicht auf Deiner Karte oder Deinem Bankkonto. Du kannst sie für Verlängerungen und neue Bestellungen nutzen. Insgesamt schreiben wir Dir für einen Server nie mehr gut, als Du für ihn bezahlt hast, z.B. wenn Du ihn mit einem Rabatt gekauft hast.

## Grenzen beim Verkleinern

Damit Dein Server nach einem Downgrade weiter funktioniert, lassen sich manche Werte nicht beliebig senken. Der Dialog sperrt die zu kleinen Stufen und sagt Dir, warum:

| Hinweis im Dialog | Bedeutung |
| --- | --- |
| „Kleiner als … geht gerade nicht“ | Dein Server belegt bereits so viel Speicher. Lösche zuerst Dateien, z.B. alte Welten, die Du nicht mehr brauchst. |
| „Weniger als … Plätze gehen gerade nicht“ | Du hast mehr Backups gespeichert, als die kleinere Stufe erlaubt. Lösche zuerst Backups. |
| „Weniger als … Instanzen gehen gerade nicht“ / „Weniger als … Datenbanken gehen gerade nicht“ | Lösche zuerst Instanzen oder Datenbanken. |
| „Verkleinern gerade nicht möglich“ | Wir konnten die Belegung gerade nicht messen. Behalten oder Vergrößern geht trotzdem. Versuch es später noch einmal. |
| „Der Speicher dieses Servers kann nicht verkleinert werden.“ | Bei diesem Server ist ein kleinerer Speicher grundsätzlich nicht möglich. |

Bei einem Rootserver kann außerdem das installierte Betriebssystem eine Mindestausstattung brauchen. Dann wechselst Du vorher zu einem passenden Betriebssystem.

## Was nach der Änderung passiert

- **Alle Produkte:** Wie die Übersicht im Dialog sagt, wird die neue Konfiguration sofort angewendet.
- **Rootserver:** Ändern sich CPU-Kerne, Arbeitsspeicher oder wird der Speicher größer, starten wir Deinen Rootserver dabei neu. Ein kleinerer Speicher löst keinen Neustart aus.
- Bei einigen Rootserver-Paketen kannst Du beim Upgrade **Speicher nicht upgraden** ankreuzen. Dann behältst Du Deine aktuelle Speichergröße und kannst später leichter wieder auf ein kleineres Paket wechseln. Du zahlst trotzdem den vollen Preis des neuen Pakets.
- Der neue Monatspreis gilt ab jetzt auch für alle weiteren Verlängerungen und die automatische Verlängerung.

> [!WARNING]
> Bei einem Rootserver unterbricht der Neustart laufende Verbindungen und Dienste. Plane die Änderung so, dass gerade niemand auf den Server angewiesen ist.

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket). Wie Du Guthaben aufbuchst, liest Du unter [Guthaben aufladen](/tutorials/general/billing/top-up-balance).
