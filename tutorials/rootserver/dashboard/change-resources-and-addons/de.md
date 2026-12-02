---
slug: "ressourcen-und-addons-aendern"
language: "de"
title: "So änderst Du die Ressourcen Deines Rootservers und buchst Addons"
description: "CPU-Kerne, Arbeitsspeicher, Speicherplatz und weitere Ressourcen Deines Rootservers ändern und Addons buchen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Ressourcen und Addons"
sort: 9
related: ["general/billing/upgrade-or-downgrade", "rootserver/windows/windows-hard-drive-expand", "rootserver/dashboard/understand-traffic", "rootserver/dashboard/create-and-restore-backups"]
---

Braucht Dein Rootserver mehr Leistung oder mehr Platz, passt Du seine Ressourcen direkt in der Verwaltung an. Über **Ressourcen ändern** stellst Du z.B. CPU-Kerne, Arbeitsspeicher und Speicherplatz ein. Bietet Dein Paket **Addons** an, buchst Du sie über einen eigenen Dialog dazu. Diese Anleitung erklärt, was dabei auf Deinem Server passiert, und wann er neu gestartet wird.

> [!NOTE]
> Wie Preis, Bezahlung und Gutschrift bei einem Upgrade oder Downgrade funktionieren, erklärt die allgemeine Anleitung [Upgrade oder Downgrade](/tutorials/general/billing/upgrade-or-downgrade). Hier geht es um die Besonderheiten beim Rootserver.

## Voraussetzungen

- Für **Ressourcen ändern** brauchst Du im Team das Recht **Ressourcen ändern**, für Addons das Recht **Addons verwalten**. Beide sind standardmäßig dem Inhaber des Teams vorbehalten, weil sie Kosten verursachen.
- Ist Dein Server abgelaufen oder gesperrt, sind beide Dialoge nicht verfügbar. Verlängere ihn zuerst, siehe [Dienste verlängern](/tutorials/general/billing/renew-services).

## Ressourcen ändern öffnen

Den Dialog **Ressourcen ändern** erreichst Du auf mehreren Wegen:

![Box „Ressourcennutzung“ mit CPU, RAM, Speicher und Traffic und markiertem Link „Ressourcen ändern“](images/01-ressourcen-aendern-oeffnen.webp)

- Klicke in der Kopfzeile Deines Servers auf das Blitz-Symbol **Ressourcen ändern**.
- Öffne das Dropdown **Aktionen** und wähle **Ressourcen ändern**.
- Klicke in der **Übersicht** in der Box **Ressourcennutzung** auf **Ressourcen ändern**.
- Klicke in der **Übersicht** in der Box **Aktuelles Paket** auf **Paket ändern**. Diese Box siehst Du nur, wenn Dein Server ein Paket hat.
- Ist Dein Speicherplatz fast voll, zeigt die Box **Ressourcennutzung** den Hinweis **Dein Speicherplatz ist voll!** mit dem Button **Speicherplatz upgraden**.

## Ressourcen anpassen

1. **Dialog öffnen**\
   Öffne den Dialog **Ressourcen ändern** über einen der oben genannten Wege. Du landest im Schritt **Konfiguration**.

2. **Paket oder Werte wählen**\
   Hat Dein Server ein Paket, wählst Du hier ein anderes Paket aus, Dein jetziges ist mit **Aktuell** markiert. Sonst stellst Du die gewünschten Werte einzeln ein. Welche Ressourcen und Stufen Du wählen kannst, z.B. CPU-Kerne, Arbeitsspeicher, Speicherplatz, Traffic, Backup-Plätze oder geplante Aufgaben, hängt von Deinem Paket ab und wird Dir im Dialog angezeigt.

3. **Preis prüfen**\
   Unten im Dialog siehst Du unter **Monatlicher Preis** den neuen Monatspreis und unter **Zu zahlen** den Betrag für die restliche Laufzeit. Wird es günstiger, steht dort **Gutschrift**, ändert sich der Preis nicht, **Keine Änderung**. Kostet die Änderung etwas, wählst Du im Schritt **Bezahlung**, wie Du sie bezahlen möchtest.

   ![Dialog „Ressourcen ändern“ im Schritt „Konfiguration“ mit den Paketen KOHLE (aktuell) und EISEN (gewählt) und markierter Preisanzeige unten: „Zu zahlen“ für den Rest der Laufzeit und „Monatlicher Preis“ 13,99 €](images/02-ressourcen-konfiguration.webp)

4. **Änderung bestätigen**\
   Prüfe im Schritt **Übersicht** die Angaben **Aktueller Monatspreis**, **Neuer Monatspreis** und bei einem Paketwechsel **Neues Paket** und bestätige die Änderung mit **Ressourcen ändern**.

> [!NOTE]
> Hat Dein Server nur noch wenig Laufzeit, zeigt der Dialog für mehr Ressourcen den Hinweis **Bitte erst verlängern**. Verlängere Deinen Server dann zuerst über **Server verlängern**.

## Was auf Deinem Server passiert

Nicht jede Änderung erreicht Deinen Server auf dieselbe Weise:

| Änderung | Auswirkung auf den Server |
| --- | --- |
| CPU-Kerne | Der Server wird neu gestartet. |
| Arbeitsspeicher | Der Server wird neu gestartet. |
| Mehr Speicherplatz | Die Festplatte wird vergrößert, der Server wird neu gestartet. |
| Weniger Speicherplatz | Die Festplatte bleibt so groß wie bisher, kein Neustart. |
| Traffic | Nur das monatliche Volumen ändert sich, kein Neustart. |
| Backup-Plätze, geplante Aufgaben | Nur die Anzahl der Plätze ändert sich, kein Neustart. |

> [!WARNING]
> Wählst Du weniger Backup-Plätze, als Du gerade belegst, können die ältesten nicht gesperrten Backups beim Übernehmen der Änderung gelöscht werden, z.B. wenn sich mit derselben Änderung auch der Speicherplatz ändert. Sperre Backups, die Du behalten willst, vorher über **Sperren**, siehe [Backups erstellen und wiederherstellen](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!WARNING]
> Der Neustart nach einer Änderung an CPU-Kernen, Arbeitsspeicher oder Speicherplatz ist ein harter Neustart: Der Server wird gestoppt, ohne vorher sauber heruntergefahren zu werden, und danach wieder gestartet. Speichere offene Arbeit und beende wichtige Programme, bevor Du die Änderung bestätigst.

### Nach einer Vergrößerung des Speicherplatzes

Die virtuelle Festplatte wird größer, die Partition im Betriebssystem aber nicht in jedem Fall automatisch. Prüfe nach dem Neustart, ob Dein System den neuen Platz nutzt, unter Linux z.B. mit `df -h`. Unter Windows erweiterst Du das Laufwerk C: selbst, siehe [C:-Festplatte erweitern](/tutorials/rootserver/windows/windows-hard-drive-expand).

### Speicherplatz verkleinern

Eine bestehende Festplatte wird nie verkleinert. Wählst Du weniger Speicherplatz, bleibt das Laufwerk Deines Servers technisch so groß wie bisher, und Deine Daten bleiben unverändert.

## Backup-Plätze und Aufgaben-Plätze erweitern

Für Backups und geplante Aufgaben gibt es eigene Abkürzungen in den Dialog **Ressourcen ändern**:

| Seite | Button |
| --- | --- |
| **Backups** | **Backup-Plätze erweitern** oben rechts, nur für Team-Inhaber und nur, solange Dein Paket mehr Plätze anbietet |
| **Geplante Aufgaben** | **Mehr Plätze buchen** statt **Zeitplan erstellen**, sobald alle Plätze belegt sind, nur für Team-Inhaber und nur, solange Dein Paket mehr Plätze anbietet |

Der Dialog öffnet sich dann direkt mit der passenden Einstellung.

## Addons buchen

Addons sind zusätzliche Leistungen, die Du zu Deinem Paket dazubuchst.

1. **Addons öffnen**\
   Öffne das Dropdown **Aktionen** und wähle **Addons**. Hast Du schon Addons gebucht, findest Du sie auch in der Box **Aktuelles Paket** mit dem Link **Verwalten**. Es öffnet sich der Dialog **Addons verwalten**.

2. **Addons auswählen**\
   Wähle im Schritt **Addons auswählen** die gewünschten Addons. Neben jedem Addon steht, ob es **Verfügbar**, **Ausverkauft** oder **Demnächst** buchbar ist.

3. **Zahlung wählen**\
   Kostet die Änderung etwas, wählst Du im Schritt **Zahlung** Deine Zahlungsmethode.

4. **Zusammenfassung prüfen**\
   Prüfe im Schritt **Zusammenfassung** Deine Auswahl und klicke auf **Addons aktualisieren**.

> [!NOTE]
> Den Eintrag **Addons** siehst Du nur, wenn Dein Paket Addons anbietet. Welche Addons es für Deinen Server gibt, zeigt Dir der Dialog. Was dort nicht steht, ist für Deinen Server derzeit nicht buchbar.

### Was die einzelnen Addons bewirken

| Addon | Auswirkung |
| --- | --- |
| Traffic | Erhöht Dein monatliches Traffic-Volumen, kein Neustart. Mehr dazu unter [Traffic-Volumen und Drosselung verstehen](/tutorials/rootserver/dashboard/understand-traffic). |
| Zusätzliche IPv4-Adresse | Dein Server bekommt eine weitere IPv4-Adresse. Du siehst sie danach auf der Seite **Netzwerk**. |
| Externer Speicher | Eine zusätzliche, leere Festplatte neben Deiner Systemfestplatte. Siehe den Abschnitt unten. |
| CPU-Kerne, Arbeitsspeicher | Mehr Leistung, der Dialog weist mit **Neustart erforderlich** darauf hin, dass der Server neu gestartet wird. |

### Externer Speicher

- Die zusätzliche Festplatte wird roh angehängt. Formatiere und mounte sie nach dem ersten Anhängen einmalig im Betriebssystem. Bis dahin erinnert Dich die Box **Ressourcennutzung** unter **Externer Speicher** mit einem Hinweis daran.
- Sie kann nur wachsen, nicht schrumpfen.
- Sie ist standardmäßig nicht in Deinen Backups enthalten.
- Bei einer Neuinstallation des Servers wird sie leer neu angelegt, alle Daten darauf gehen verloren.

### Addons entfernen

> [!CAUTION]
> Entfernst Du eine zusätzliche IPv4-Adresse oder externen Speicher, werden die Adresse bzw. die Festplatte mit allen Daten darauf endgültig freigegeben. Der Dialog zeigt dann **Unumkehrbare Änderung** und Du musst bestätigen: **Ich bestätige, dass die betroffenen Ressourcen endgültig freigegeben werden**. Sichere vorher alle Daten, die Du behalten möchtest.

Beim Entfernen einer IP-Adresse kannst Du zusätzlich **Firewall-Regeln für entfernte IPs mitentfernen** wählen. Ohne diese Option bleiben Firewall-Regeln, die die Adresse enthalten, erhalten. Prüfe sie danach unter [Firewall einrichten](/tutorials/rootserver/dashboard/set-up-firewall).

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne die Server-ID.
