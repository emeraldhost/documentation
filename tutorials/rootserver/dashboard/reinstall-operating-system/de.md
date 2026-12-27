---
slug: "betriebssystem-neu-installieren"
language: "de"
title: "So installierst Du das Betriebssystem Deines Rootservers neu oder wechselst es"
description: "Deinen Rootserver in der Verwaltung neu installieren, dabei ein anderes Betriebssystem wählen und wissen, was gelöscht wird und was bleibt"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Betriebssystem neu installieren"
sort: 11
related: ["rootserver/dashboard/create-and-restore-backups", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/manage-ssh-keys", "rootserver/dashboard/mount-iso-and-rescue"]
---

Mit **Server neu installieren** setzt Du Deinen Rootserver auf ein frisches Betriebssystem zurück. Das hilft, wenn Dein System nicht mehr sauber läuft, Du von vorn beginnen möchtest oder ein anderes Betriebssystem nutzen willst, z.B. eine neuere Linux-Version. Dabei werden alle Daten auf dem Server gelöscht.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:44](https://www.youtube.com/watch?v=w6-gGOYewME&t=44s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

> [!CAUTION]
> Eine Neuinstallation löscht alle Daten, Konfigurationen und installierte Software auf Deinem Server unwiderruflich. Sichere vorher alles, was Du behalten möchtest, z.B. mit einem Backup, siehe [Backups erstellen und wiederherstellen](/tutorials/rootserver/dashboard/create-and-restore-backups).

## Voraussetzungen

- Du brauchst im Team das Recht **Server neu installieren**. Weil es Daten löscht, ist es im Team als „Kann Daten löschen“ gekennzeichnet.
- Dein Server ist nicht abgelaufen oder gesperrt.
- Gerade läuft keine andere Aktion, z.B. ein Backup.

## Server neu installieren

1. **Dialog öffnen**\
   Öffne die Verwaltung Deines Rootservers. Öffne oben rechts das Dropdown **Aktionen** und wähle **Server neu installieren**. Alternativ klickst Du in der Kopfzeile auf den Namen des Betriebssystems (Tooltip **Betriebssystem ändern**). Es öffnet sich der Dialog **Server neu installieren**.

   ![Geöffnetes Dropdown „Aktionen“ mit markiertem Eintrag „Server neu installieren“](images/01-aktionen-neu-installieren.webp)

2. **Betriebssystem wählen**\
   Wähle eines der angebotenen Betriebssysteme. Dein aktuelles Betriebssystem ist bereits ausgewählt. Behältst Du es, wird dasselbe System frisch installiert. Wählst Du ein anderes, wechselst Du damit das Betriebssystem.

   ![Dialog „Server neu installieren“ mit der Warnung vor Datenverlust, dem vorausgewählten aktuellen Betriebssystem Debian 13 (1) und dem Button „Ja, neu installieren“ (2)](images/02-betriebssystem-waehlen.webp)

3. **Warnung lesen**\
   Der Dialog weist Dich darauf hin, dass alle Daten auf dem Server gelöscht werden und die Aktion nicht rückgängig gemacht werden kann.

4. **Neuinstallation starten**\
   Klicke auf **Ja, neu installieren**. Mit **Abbrechen** schließt Du den Dialog, ohne etwas zu ändern.

5. **Warten**\
   Es erscheint die Meldung „Server wird neu installiert“. Der Vorgang dauert mehrere Minuten. Währenddessen zeigt die Kopfzeile den Hinweis **Aktion läuft** und andere Aktionen sind gesperrt. Danach startet Dein Server automatisch.

Den Fortschritt siehst Du in der linken Seitenleiste unter **Aktionen** als Eintrag **Neuinstallation**.

## Welche Betriebssysteme Du wählen kannst

Welche Betriebssysteme angeboten werden, hängt von Deinem Paket ab. Manche Systeme brauchen eine Mindestausstattung, z.B. mehr Arbeitsspeicher, Speicherplatz oder Kerne. Erfüllt Dein Server sie nicht, ist das System im Dialog ausgegraut. Mehr Leistung buchst Du über **Ressourcen ändern**, siehe [Ressourcen und Addons ändern](/tutorials/rootserver/dashboard/change-resources-and-addons).

Ist Dein aktuell installiertes System mit den Ressourcen Deines Servers nicht mehr kompatibel, zeigt der Dialog einen Hinweis: Du kannst es weiter nutzen, bei einer Neuinstallation steht es aber nicht mehr zur Auswahl.

## Was gelöscht wird und was bleibt

| Wird gelöscht | Bleibt erhalten |
| --- | --- |
| Alle Dateien, Datenbanken, Programme und Einstellungen auf dem Server | Deine IP-Adressen |
| Benutzer, die Du im System angelegt hast | Das Passwort unter **Root-Passwort** in der Verwaltung |
| Ein Passwort, das Du im System selbst geändert hast | Deine Firewall-Regeln aus der Verwaltung |
| Inhalte auf einem gebuchten **Externer Speicher** (wird leer neu angelegt) | Deine Backups unter **Backups** |

Nach der Neuinstallation meldest Du Dich unter Linux mit `root`, unter Windows mit `Administrator` und dem Passwort an, das in der **Übersicht** unter **Root-Passwort** steht. Siehe [Root-Passwort anzeigen oder neu setzen](/tutorials/rootserver/dashboard/show-or-reset-root-password).

Bei Linux-Systemen schreibt die Neuinstallation außerdem die SSH-Schlüssel wieder auf den Server, die Du bei der Bestellung ausgewählt hast, sofern ihr Besitzer noch zu Deinem Team gehört. Mehr dazu unter [SSH-Schlüssel hinterlegen](/tutorials/rootserver/dashboard/manage-ssh-keys).

## Fehlermeldungen

| Meldung | Bedeutung |
| --- | --- |
| „Anforderungen nicht erfüllt“ | Dein Server erfüllt die Mindestausstattung des gewählten Systems nicht. Die Meldung nennt, was fehlt. |
| „Ungültiges Betriebssystem“ | Das gewählte System ist für Dein Produkt nicht verfügbar. |
| „Keine Betriebssystem-Option“ | Für Dein Produkt gibt es keine Auswahl an Betriebssystemen. Wende Dich an den Support. |
| „Server nicht verfügbar“ | Gerade läuft eine andere Aktion. Versuche es nach deren Abschluss erneut. |

> [!TIP]
> Möchtest Du ein System installieren, das nicht in der Auswahl steht, kannst Du es von einem ISO-Image installieren. Wie das geht, erfährst Du unter [ISO einhängen und Rescue-System nutzen](/tutorials/rootserver/dashboard/mount-iso-and-rescue). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
