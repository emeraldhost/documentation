---
slug: "ip-adressen-und-reverse-dns-verwalten"
language: "de"
title: "So verwaltest Du IP-Adressen und Reverse DNS Deines Rootservers"
description: "IPv4- und IPv6-Adressen Deines Rootservers ansehen und Reverse-DNS-Einträge (rDNS) für IPv4 und IPv6 setzen"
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
short_title: "IP-Adressen und rDNS"
sort: 6
related: ["rootserver/dashboard/set-up-firewall", "domains/manage-dns-records", "domains/about-dns-records", "rootserver/dashboard/overview-and-power"]
---

Auf der Seite **Netzwerk** in der Verwaltung Deines Rootservers siehst Du alle IP-Adressen Deines Servers und setzt für sie Reverse-DNS-Einträge. Einen solchen Eintrag brauchst Du vor allem, wenn Du einen eigenen Mailserver betreibst, denn viele Mailserver prüfen ihn beim Empfang.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:40](https://www.youtube.com/watch?v=w6-gGOYewME&t=100s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

> [!NOTE]
> Für diese Seite brauchst Du im Team das Recht **Netzwerk & rDNS**. Ist Dein Server abgelaufen, ist die Seite nicht erreichbar. Ist er gesperrt, kannst Du keine Einträge ändern.

## Was ist Reverse DNS?

Normalerweise löst DNS einen Namen in eine IP-Adresse auf: Ein **A-Eintrag** verweist z.B. `server.emerald.game` auf eine IPv4-Adresse, ein **AAAA-Eintrag** auf eine IPv6-Adresse. **Reverse DNS** (kurz rDNS) ist der umgekehrte Weg: Zu einer IP-Adresse gehört ein Name. Dieser Eintrag heißt **PTR-Eintrag** und wird beim Betreiber der IP-Adresse gesetzt, deshalb stellst Du ihn in der Verwaltung ein und nicht bei Deiner Domain.

Beide Richtungen müssen zusammenpassen: Der Name im PTR-Eintrag muss per A- oder AAAA-Eintrag wieder auf genau diese IP-Adresse zeigen. Das prüft die Verwaltung beim Speichern.

## IP-Adressen ansehen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Rootservers.

2. **Netzwerk öffnen**\
   Klicke in der linken Seitenleiste auf **Netzwerk**.

Die Tabelle zeigt Dir:

| Spalte | Bedeutung |
| --- | --- |
| **IP-Adresse** | Die Adresse mit dem Hinweis IPv4 oder IPv6. **Primär** markiert die Hauptadresse Deines Servers. |
| **Gateway** | Das Gateway, über das Dein Server ins Internet geht. Dein Server bekommt diese Einstellung automatisch. |
| **rDNS** | Der aktuelle Reverse-DNS-Eintrag. Bei IPv6 siehst Du zusätzlich, wie viele weitere Einträge es gibt. |

Alle IPv4-Adressen werden einzeln aufgeführt. Für IPv6 bekommt Dein Server ein ganzes Netz, in der Tabelle steht dafür nur die Hauptadresse des Netzes, die auf `::` endet.

IP-Adressen, Gateway und Hostname Deines Servers kannst Du hier nicht ändern. Die Seite dient nur zum Ansehen und für rDNS.

## Reverse DNS für IPv4 setzen

1. **A-Eintrag anlegen**\
   Lege zuerst bei Deiner Domain einen A-Eintrag an, der den gewünschten Namen auf die IPv4-Adresse Deines Servers verweist, z.B. `server.emerald.game` auf `169.254.169.254`. Liegt Deine Domain bei EmeraldHost, erfährst Du unter [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records), wie das geht.

2. **Dialog öffnen**\
   Klicke auf der Seite **Netzwerk** in der Zeile der IPv4-Adresse auf **rDNS bearbeiten**. Es öffnet sich der Dialog **rDNS für IPv4 bearbeiten**.

   ![Tabelle der Seite „Netzwerk“ mit primärer IPv4-Adresse und IPv6-Netz, markiert ist „rDNS bearbeiten“ in der Zeile der IPv4-Adresse](images/01-rdns-bearbeiten.webp)

3. **Hostnamen eintragen**\
   Trage unter **Hostname (PTR)** den Namen ein, z.B. `server.emerald.game`. Erlaubt sind nur Kleinbuchstaben, Ziffern, Punkte und Bindestriche.

   ![Dialog „rDNS für IPv4 bearbeiten“ für 169.254.169.254 mit server.emerald.game im markierten Feld „Hostname (PTR)“](images/02-rdns-ipv4-hostname.webp)

4. **Speichern**\
   Klicke auf **Speichern**. Hat alles geklappt, erscheint „Der rDNS-Eintrag wurde gespeichert.“

Willst Du einen Eintrag entfernen, leere das Feld **Hostname (PTR)** und speichere.

## Reverse DNS für IPv6 setzen

Bei IPv6 kannst Du für mehrere Adressen aus Deinem Netz eigene Einträge anlegen.

1. **AAAA-Einträge anlegen**\
   Lege für jeden Namen einen AAAA-Eintrag an, der auf die passende IPv6-Adresse zeigt.

2. **Dialog öffnen**\
   Klicke in der Zeile der IPv6-Adresse auf **rDNS bearbeiten**. Es öffnet sich der Dialog **rDNS für IPv6 bearbeiten**. Der Hinweis **IPv6 Netzwerk** nennt Dir die Größe und Adresse Deines Netzes.

3. **Hauptadresse eintragen**\
   Der erste Eintrag gehört zur Hauptadresse `::`. Das Feld **IP-Adresse** dieser Hauptadresse kannst Du nicht ändern und den Eintrag nicht entfernen, den **Hostname (PTR)** aber schon.

4. **Weitere Adressen hinzufügen**\
   Klicke auf **Weitere rDNS-Adresse hinzufügen**. Trage unter **IP-Adresse** hinter dem angezeigten Netz den letzten Teil der Adresse ein, den sogenannten Suffix, z.B. `::1`, und darunter unter **Hostname (PTR)** den Namen. Der Suffix muss innerhalb Deines Netzes liegen und darf nur einmal vorkommen. Insgesamt sind bis zu 50 Einträge möglich.

   ![Dialog „rDNS für IPv6 bearbeiten“ mit dem Hinweis „IPv6 Netzwerk“ und der Hauptadresse, markiert sind der Button „Weitere rDNS-Adresse hinzufügen“ (1) und der neue Eintrag mit Suffix ::1 und dem Hostnamen mail.emerald.game (2)](images/03-rdns-ipv6-weitere-adresse.webp)

5. **Speichern**\
   Klicke auf **Speichern**. Hat alles geklappt, erscheint „Die rDNS-Einträge wurden gespeichert.“

Entfernst Du eine Zeile und speicherst, wird der Eintrag für diese Adresse gelöscht. Ist ein Suffix ungültig, wird nichts gespeichert, auch nicht die übrigen Einträge.

## Wenn das Speichern nicht klappt

| Meldung | Ursache und Lösung |
| --- | --- |
| „… zeigt nicht auf …“ | Der Name zeigt noch nicht per A- oder AAAA-Eintrag auf diese IP-Adresse. Lege den Eintrag an oder korrigiere ihn. Hast Du ihn gerade erst angelegt, warte ein paar Minuten und versuche es erneut. |
| „Nur Kleinbuchstaben, Ziffern, Punkte und Bindestriche sind erlaubt“ | Schreibe den Namen klein und ohne Leerzeichen, z.B. `server.emerald.game` statt `Server.Emerald.Game`. Diese Meldung gibt es nur bei IPv6. Bei IPv4 bleibt der Dialog ohne Meldung offen, prüfe dann die Schreibweise. |
| „Muss innerhalb Deines …-Netzes liegen“ | Der IPv6-Suffix liegt außerhalb Deines Netzes. Prüfe den Suffix anhand des Hinweises **IPv6 Netzwerk**. |
| „Der rDNS-Eintrag konnte gerade nicht gespeichert werden …“ | Ein vorübergehender Fehler. Versuche es später erneut oder öffne ein Support-Ticket. |

> [!TIP]
> Prüfe nach dem Speichern, ob der Eintrag in der Spalte **rDNS** steht. Bis andere Server den neuen Eintrag sehen, kann es etwas dauern.

## Eigener Mailserver

Für einen eigenen Mailserver brauchst Du neben dem Reverse-DNS-Eintrag auch ausgehenden Mailversand. Der ist auf Rootservern standardmäßig über die TCP-Ports `25`, `465` und `587` gesperrt (Spam-Schutz). Per [Support-Ticket](/tutorials/general/create-support-ticket) lässt sich der Versand freischalten. Mehr dazu unter [Firewall einrichten](/tutorials/rootserver/dashboard/set-up-firewall).
