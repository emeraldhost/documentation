---
slug: "firewall-einrichten"
language: "de"
title: "So richtest Du die Firewall Deines Rootservers ein"
description: "Firewall-Regeln für Deinen Rootserver anlegen, typische Fehler vermeiden und Dich nach einer Aussperrung wieder freischalten"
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
short_title: "Firewall einrichten"
sort: 5
related: ["rootserver/dashboard/use-vnc-console", "rootserver/basic-configuration/install-ufw", "rootserver/windows/open-windows-firewall-ports", "rootserver/dashboard/manage-ip-addresses-and-reverse-dns"]
---

Mit der **Firewall** in der Verwaltung Deines Rootservers legst Du fest, welcher Datenverkehr Deinen Server erreichen und verlassen darf. Die Regeln wirken vor Deinem Server, also unabhängig davon, welches Betriebssystem darauf läuft. Diese Anleitung erklärt Dir die Begriffe, zeigt Dir jedes Feld beim Anlegen einer Regel und hilft Dir, wenn Du Dich ausgesperrt hast.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:05](https://www.youtube.com/watch?v=w6-gGOYewME&t=125s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

> [!NOTE]
> Für die Firewall brauchst Du im Team das Recht **Firewall**. Ist Dein Server abgelaufen, ist die Seite nicht erreichbar. Ist er gesperrt oder läuft gerade eine andere Aktion wie ein Backup oder eine Neuinstallation, kannst Du keine Regeln ändern. Versuche es dann nach Abschluss der Aktion erneut.

## Die wichtigsten Begriffe

| Begriff | Bedeutung |
| --- | --- |
| **Eingehend (IN)** | Datenverkehr, der von außen zu Deinem Server kommt, z.B. ein Besucher Deiner Webseite oder Deine SSH-Verbindung. |
| **Ausgehend (OUT)** | Datenverkehr, den Dein Server selbst nach außen schickt, z.B. beim Laden von Updates oder beim Aufruf einer Webseite. |
| `ACCEPT` | Der Datenverkehr wird erlaubt. |
| `DROP` | Der Datenverkehr wird verworfen, ohne Antwort. Für den Absender sieht es so aus, als wäre niemand da. |
| `REJECT` | Der Datenverkehr wird abgelehnt, der Absender bekommt eine Ablehnung zurück. |
| `TCP` | Verbindungsprotokoll für die meisten Dienste, z.B. Webseiten (80, 443), SSH (22) und Remotedesktop (3389). |
| `UDP` | Verbindungsloses Protokoll, z.B. für DNS (53), viele Gameserver und Sprachdienste. |
| **Quell-Port** | Der Port auf der Seite des Absenders. Beim Verbindungsaufbau wählt der Absender ihn meist zufällig. Lass das Feld fast immer leer. |
| **Ziel-Port** | Der Port, an den der Datenverkehr geht. Bei eingehendem Verkehr ist das der Port Deines Dienstes, z.B. `22` für SSH. |

Ein Port ist eine Nummer zwischen 1 und 65535, über die ein bestimmter Dienst auf einem Server erreichbar ist.

## So arbeitet die Firewall

- **Ohne eigene Regeln ist Dein Server in beide Richtungen erreichbar.** Eine unsichtbare, eingebaute Regel erlaubt allen Datenverkehr zu und von den IP-Adressen Deines Servers.
- **Zum Einschränken legst Du `DROP`-Regeln an.** Eine `ACCEPT`-Regel brauchst Du nur als Ausnahme von einer Sperre, z.B. „Port 22 sperren, aber für meine IP-Adresse erlauben“.
- **Drei Systemregeln sind fest eingebaut.** Sie sperren den ausgehenden Mailversand über die TCP-Ports `25`, `465` und `587` (Spam-Schutz). Du siehst sie in der Liste mit einem Schloss-Symbol. Bearbeiten, löschen, deaktivieren oder verschieben kannst Du sie nicht. Brauchst Du ausgehenden Mailversand, z.B. für einen eigenen Mailserver, lassen sie sich per [Support-Ticket](/tutorials/general/create-support-ticket) freischalten.
- **Bis zu 50 eigene Regeln** kannst Du pro Server anlegen. Die Systemregeln zählen nicht dazu.
- **Änderungen wirken sofort**, ein Neustart des Servers ist nicht nötig. Deaktivierte Regeln haben keine Wirkung.

> [!NOTE]
> **Warum steht in der Karte DROP?**\
> Oben auf der Seite zeigt die Karte **Firewall-Optionen** den **Firewall-Status** und die **Standard-Richtlinie (IN)** und **Standard-Richtlinie (OUT)**, bei neuen Servern jeweils `DROP`. Die Karte dient nur zur Anzeige, ändern kannst Du diese Werte nicht. Trotz `DROP` ist Dein Server ohne eigene Regeln erreichbar, denn die eingebaute Regel für die IP-Adressen Deines Servers greift vor der Standard-Richtlinie. Steht beim **Firewall-Status** „Nein“, haben Deine Regeln keine Wirkung. Melde Dich in diesem Fall per Support-Ticket.

## Firewall öffnen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Rootservers.

2. **Firewall öffnen**\
   Klicke in der linken Seitenleiste auf **Firewall**. Du siehst die Karte **Firewall-Optionen** und darunter die Liste der Regeln mit den Spalten **Priorität**, **Richtung**, **Aktion**, **Protokoll**, **Port**, **Kommentar** und **Status**.

   ![Karte „Firewall-Optionen“ mit Firewall-Status „Ja“ und der Standard-Richtlinie DROP für eingehenden und ausgehenden Verkehr (1), darunter der Button „Regel erstellen“ (2)](images/01-firewall-optionen.webp)

In der Spalte **Port** steht nur der Ziel-Port. Quell-Adresse, Ziel-Adresse und Quell-Port siehst Du erst, wenn Du eine Regel bearbeitest. Über das Suchfeld **Regeln durchsuchen...** findest Du Regeln anhand ihres Kommentars.

## Regel erstellen

1. **Dialog öffnen**\
   Klicke auf **Regel erstellen**. Es öffnet sich der Dialog **Firewall-Regel erstellen**.

   ![Dialog „Firewall-Regel erstellen“ mit leerem Quell-Port (1) und Ziel-Port 443 (2)](images/02-firewall-regel-erstellen.webp)

2. **Richtung wählen**\
   Wähle unter **Richtung** entweder **Eingehend (IN)** für Verkehr zu Deinem Server oder **Ausgehend (OUT)** für Verkehr, den Dein Server verschickt. Voreingestellt ist **Eingehend (IN)**.

3. **Aktion wählen**\
   Wähle unter **Aktion** `ACCEPT`, `DROP` oder `REJECT`. Voreingestellt ist `ACCEPT`. Zum Sperren brauchst Du `DROP` oder `REJECT`.

4. **Protokoll wählen**\
   Wähle unter **Protokoll** `TCP`, `UDP`, `ICMP`, `ICMPv6`, `GRE` oder `ESP`. Voreingestellt ist `TCP`. Eine Option für alle Protokolle gibt es nicht: Willst Du TCP und UDP sperren, legst Du zwei Regeln an.

5. **Quell-Adresse eintragen (optional)**\
   Im Bereich **Quelle** legst Du unter **Quell-Adresse (optional)** fest, von welchen Adressen der Verkehr kommen muss, damit die Regel greift. Tippe eine IP-Adresse oder ein Netz wie `169.254.169.254` oder `169.254.169.0/24` ein und bestätige mit der Eingabetaste. Darunter kannst Du **Beliebige IPv4**, **Beliebige IPv6** oder die IP-Adresse Deines Servers per Klick hinzufügen. Leer bedeutet: von jeder Adresse.

   ![Markiertes Feld „Quell-Adresse (optional)“ unter „Quelle“ im Dialog „Firewall-Regel erstellen“ mit der eingetragenen Adresse 169.254.169.254, darunter die Vorschläge „Beliebige IPv4“, „Beliebige IPv6“ und die IP-Adresse des Servers](images/03-quell-adresse.webp)

6. **Quell-Port leer lassen**\
   Das Feld **Quell-Port** lässt Du in fast allen Fällen leer. Warum, steht unten im Abschnitt „Die zwei häufigsten Fehler“.

7. **Ziel-Adresse eintragen (optional)**\
   Im Bereich **Ziel** legst Du unter **Ziel-Adresse (optional)** fest, an welche Adressen der Verkehr gehen muss. Bei eingehenden Regeln lässt Du das Feld meist leer.

8. **Ziel-Port eintragen**\
   Trage unter **Ziel-Port** den Port Deines Dienstes ein, z.B. `443`. Mehrere Ports trennst Du mit Komma ohne Leerzeichen (`80,443`), einen Bereich schreibst Du mit Doppelpunkt (`8000:9000`). Der Hinweis unter dem Feld zeigt Leerzeichen und Bindestrich, gespeichert wird aber nur die Schreibweise mit Komma und Doppelpunkt. Leer bedeutet: alle Ports.

9. **Kommentar eintragen**\
   Im Bereich **Optionen** beschreibst Du unter **Kommentar**, wofür die Regel da ist, z.B. „SSH nur von zu Hause“. Nur nach dem Kommentar kannst Du später suchen.

10. **Regel speichern**\
    Lass **Regel aktivieren** angehakt, damit die Regel sofort wirkt, und klicke auf **Erstellen**. Die neue Regel erscheint am Ende der Liste.

> [!WARNING]
> **Schreibweise der Ports**\
> Der Hinweis im Dialog nennt als Beispiel „80, 443, 8000-9000“. So wird die Eingabe abgelehnt. Schreibe mehrere Ports ohne Leerzeichen und Bereiche mit Doppelpunkt, also `80,443,8000:9000`. Bei einer falschen Schreibweise erscheint beim Speichern „Ein Fehler ist aufgetreten“, und unter dem betroffenen Feld steht der Grund, derzeit auf Englisch, z.B. „The destination_port has an invalid port format …“. Prüfe dann die Schreibweise der Ports und Adressen.

Bei den Adressen gilt außerdem: Eine Liste darf nur IPv4- oder nur IPv6-Adressen enthalten, Quelle und Ziel müssen zur selben Adressfamilie gehören. `ICMP` funktioniert nur mit IPv4-Adressen, `ICMPv6` nur mit IPv6-Adressen.

## Die zwei häufigsten Fehler

### Fehler 1: Quell-Port ausgefüllt

Viele tragen denselben Port bei **Quell-Port** und **Ziel-Port** ein, z.B. zweimal `25565`. Dann greift die Regel praktisch nie. Wer sich mit Deinem Server verbindet, schickt seine Anfrage von einem zufälligen Port auf seiner Seite (z.B. `51234`) an den Port Deines Dienstes (`25565`). Eine Regel mit Quell-Port `25565` passt also nicht auf diese Verbindung.

So machst Du es richtig: Trage den Port Deines Dienstes nur bei **Ziel-Port** ein und lass **Quell-Port** leer.

### Fehler 2: DROP mit Erlauben verwechselt oder ausgehende Ports gesperrt

`DROP` sperrt, es erlaubt nichts. Wer „Port 80 und 443 freigeben“ möchte und dafür `DROP`-Regeln anlegt, erreicht das Gegenteil. Freigeben musst Du nichts, eingehend ist ohne eigene Regeln bereits alles erreichbar.

Besonders folgenreich sind `DROP`-Regeln mit der Richtung **Ausgehend (OUT)** für diese Ports:

| Ziel-Port | Folge einer ausgehenden Sperre |
| --- | --- |
| `53` (UDP und TCP) | Dein Server kann keine Namen mehr auflösen. Er findet z.B. `emerald.game` nicht mehr, Updates und Downloads schlagen fehl. |
| `80` (TCP) | Dein Server kann keine Webseiten über HTTP mehr abrufen, viele Paketquellen für Updates sind nicht mehr erreichbar. |
| `443` (TCP) | Dein Server kann keine Webseiten über HTTPS mehr abrufen, Updates, Lizenzprüfungen und viele Programme funktionieren nicht mehr. |

> [!CAUTION]
> Willst Du nur verhindern, dass Besucher Deinen Webserver erreichen, sperrst Du **Eingehend (IN)** mit dem Ziel-Port `80` oder `443`. Eine Sperre mit **Ausgehend (OUT)** trifft dagegen Deinen eigenen Server, wenn er selbst etwas aus dem Internet laden möchte.

## Reihenfolge der Regeln

Dieser Abschnitt ist wichtig, sobald Du eine Sperre mit einer Ausnahme kombinierst, z.B. „Port 22 sperren, aber für meine IP-Adresse erlauben“.

- **Die erste passende Regel entscheidet.** Passt eine Regel auf den Datenverkehr, wird er erlaubt oder verworfen und weitere Regeln werden nicht mehr geprüft.
- **Die drei Systemregeln für den Mailversand werden immer zuerst geprüft.** Eine eigene `ACCEPT`-Regel für Port `25` kann sie deshalb nicht aushebeln.
- **Danach werden Deine Regeln von unten nach oben geprüft.** Die Regel, die in der Liste ganz unten steht, wird als erste geprüft, die oberste Deiner Regeln als letzte.
- **Passt keine Deiner Regeln,** greift die eingebaute Regel, die den Verkehr zu und von den IP-Adressen Deines Servers erlaubt.
- **Die Spalte Priorität** bestimmt nur die Position in der Liste: kleinere Zahl weiter oben. Eine neue Regel bekommt immer die höchste Zahl und landet ganz unten. Mit den Pfeilen links in einer Zeile tauschst Du eine Regel mit ihrer Nachbarin. Die Systemregeln bleiben immer oben.

Daraus folgt die Faustregel: **Die Ausnahme (`ACCEPT`) muss in der Liste unter der Sperre (`DROP`) stehen.** Am einfachsten legst Du zuerst die Sperre und danach die Ausnahme an, dann stimmt die Reihenfolge automatisch. Greift eine Ausnahme nicht, prüfe, ob sie über der Sperre steht, und verschiebe sie mit dem Pfeil nach unten.

> [!IMPORTANT]
> Die Bezeichnung **Priorität** und die Anordnung der Liste legen nahe, dass Regeln von oben nach unten geprüft werden. Das ist bei Deinen eigenen Regeln derzeit umgekehrt. Richte Dich nach der Faustregel oben.

## Beispiele

In allen Beispielen bleiben **Quell-Port** und **Ziel-Adresse (optional)** leer. „Sperre“ und „Ausnahme“ bedeuten dasselbe wie im Abschnitt „Reihenfolge der Regeln“: Lege die Sperre zuerst an, die Ausnahme danach.

### Webserver nur über 80 und 443 erreichbar, Verwaltung per SSH oder RDP

Alle eingehenden TCP-Verbindungen werden gesperrt, außer Webseite und Fernzugriff. Nutze `22` für SSH bei Linux oder `3389` für Remotedesktop (RDP) bei Windows.

| Feld | Sperre | Ausnahme Web | Ausnahme Fernzugriff |
| --- | --- | --- | --- |
| **Richtung** | **Eingehend (IN)** | **Eingehend (IN)** | **Eingehend (IN)** |
| **Aktion** | `DROP` | `ACCEPT` | `ACCEPT` |
| **Protokoll** | `TCP` | `TCP` | `TCP` |
| **Quell-Adresse (optional)** | leer | leer | leer |
| **Ziel-Port** | leer | `80,443` | `22` oder `3389` |
| **Kommentar** | Alles andere sperren | Webserver | SSH bzw. RDP |

> [!WARNING]
> Vergisst Du die Ausnahme für den Fernzugriff, sperrst Du Dich selbst aus. Lege die Ausnahmen direkt nach der Sperre an und prüfe danach, ob Deine Verbindung noch funktioniert.

### SSH oder RDP nur von Deiner eigenen IP-Adresse

Ersetze `169.254.169.254` durch die öffentliche IP-Adresse Deines Anschlusses.

| Feld | Sperre | Ausnahme |
| --- | --- | --- |
| **Richtung** | **Eingehend (IN)** | **Eingehend (IN)** |
| **Aktion** | `DROP` | `ACCEPT` |
| **Protokoll** | `TCP` | `TCP` |
| **Quell-Adresse (optional)** | leer | `169.254.169.254` |
| **Ziel-Port** | `22` oder `3389` | `22` oder `3389` |
| **Kommentar** | SSH für alle sperren | SSH von zu Hause |

> [!CAUTION]
> Viele Internetanschlüsse bekommen regelmäßig eine neue IP-Adresse. Ändert sich Deine Adresse, kommst Du nicht mehr per SSH oder RDP auf Deinen Server. Deaktiviere dann die Sperre in der Verwaltung oder nutze die VNC-Konsole, siehe „Ich habe mich ausgesperrt“.

### Einen einzelnen Port sperren

Ein Dienst soll von außen nicht erreichbar sein, z.B. eine Datenbank auf Port `3306`. Dafür reicht eine Regel, auf die Reihenfolge kommt es nicht an.

| Feld | Sperre |
| --- | --- |
| **Richtung** | **Eingehend (IN)** |
| **Aktion** | `DROP` |
| **Protokoll** | `TCP` |
| **Quell-Adresse (optional)** | leer |
| **Ziel-Port** | `3306` |
| **Kommentar** | Datenbank nicht öffentlich |

### Einen Anwendungs- oder Spiele-Port öffnen, nachdem alles gesperrt wurde

Du hast bereits eine Sperre für alle eingehenden TCP-Verbindungen (wie im ersten Beispiel) und möchtest zusätzlich z.B. einen Minecraft Server auf Port `25565` erreichbar machen. Lege die Ausnahme neu an, sie landet automatisch unter der Sperre. Nutzt Dein Spiel UDP, wähle `UDP` und denke daran, dass eine Sperre für TCP keinen UDP-Verkehr sperrt.

| Feld | Ausnahme |
| --- | --- |
| **Richtung** | **Eingehend (IN)** |
| **Aktion** | `ACCEPT` |
| **Protokoll** | `TCP` |
| **Quell-Adresse (optional)** | leer |
| **Ziel-Port** | `25565` |
| **Kommentar** | Minecraft Server |

## Regeln bearbeiten, deaktivieren und löschen

Jede Zeile hat rechts ein Menü mit drei Punkten:

| Aktion | Beschreibung |
| --- | --- |
| **Bearbeiten** | Öffnet den Dialog **Firewall-Regel bearbeiten** mit allen Feldern. Speichere mit **Aktualisieren**. |
| **Deaktivieren** / **Aktivieren** | Schaltet die Regel ab oder wieder an, ohne sie zu löschen. Ideal zum Testen. |
| **Löschen** | Entfernt die Regel nach Bestätigung im Dialog **Firewall-Regel löschen** dauerhaft. |

![Regelliste der Firewall mit geöffnetem Aktionsmenü der eigenen HTTPS-Regel und markiertem Eintrag „Bearbeiten“](images/04-firewall-regelliste-aktionen.webp)

Ob eine Regel gerade wirkt, siehst Du in der Spalte **Status**: **Aktiviert** oder **Deaktiviert**. Verlass Dich auf diese Spalte, wenn Du nach dem Umschalten unsicher bist.

> [!IMPORTANT]
> Das Löschen einer Regel kann nicht rückgängig gemacht werden. Willst Du eine Regel nur vorübergehend abschalten, nutze **Deaktivieren**.

## Ich habe mich ausgesperrt

Die Verwaltung im Dashboard erreichst Du immer, auch wenn Dein Server selbst nicht mehr erreichbar ist. Dort machst Du die Änderung rückgängig.

1. **Firewall öffnen**\
   Öffne die Verwaltung Deines Rootservers und klicke in der linken Seitenleiste auf **Firewall**.

2. **Ausgehende Sperren zuerst suchen**\
   Suche Zeilen mit **Richtung** `OUT` und **Aktion** `DROP` (die Systemregeln mit Schloss ausgenommen). Sie sind die häufigste Ursache, wenn Dein Server keine Updates mehr laden oder keine Webseiten mehr aufrufen kann.

3. **Neueste Regeln deaktivieren**\
   Neue Regeln stehen unten in der Liste. Wähle im Menü der untersten Regeln nacheinander **Deaktivieren** und prüfe nach jeder Regel, ob die Verbindung wieder funktioniert.

4. **Regel korrigieren oder löschen**\
   Hast Du die Ursache gefunden, korrigiere die Regel über **Bearbeiten** oder entferne sie über **Löschen**.

Hilft das nicht, liegt die Sperre vermutlich im Betriebssystem selbst, z.B. in UFW, in der Windows-Firewall oder in der SSH-Konfiguration. Dann hilft die **Konsole** in der Kopfzeile Deines Servers: Diese VNC-Konsole zeigt Dir den Bildschirm Deines Servers direkt und funktioniert unabhängig von SSH, Netzwerk und Firewall. Dafür brauchst Du im Team das Recht **VNC-Konsole**. Wie sie funktioniert, erfährst Du unter [VNC-Konsole nutzen](/tutorials/rootserver/dashboard/use-vnc-console).

## Checkliste bei Problemen

- [ ] Steht beim **Firewall-Status** „Ja“? Bei „Nein“ wirken Deine Regeln nicht.
- [ ] Ist die Regel in der Spalte **Status** **Aktiviert**?
- [ ] Stimmt die **Richtung**? Besucher Deines Servers sind **Eingehend (IN)**, Downloads Deines Servers **Ausgehend (OUT)**.
- [ ] Ist **Quell-Port** leer? Öffne dazu **Bearbeiten**, die Liste zeigt den Quell-Port nicht.
- [ ] Sind die Ports ohne Leerzeichen und Bereiche mit Doppelpunkt geschrieben (`80,443`, `8000:9000`)?
- [ ] Passt das **Protokoll**? Viele Spiele und DNS nutzen `UDP`.
- [ ] Steht eine Ausnahme unter der zugehörigen Sperre (siehe „Reihenfolge der Regeln“)?
- [ ] Gibt es eine ausgehende `DROP`-Regel für `53`, `80` oder `443`?
- [ ] Blockiert die Firewall im Betriebssystem (UFW, Windows-Firewall) den Dienst zusätzlich?
- [ ] Läuft der Dienst auf dem Server überhaupt und lauscht er auf dem erwarteten Port?

## Häufige Fragen

### Muss ich für meine Dienste ACCEPT-Regeln anlegen?

Nein. Ohne eigene Regeln ist Dein Server in beide Richtungen erreichbar. `ACCEPT` brauchst Du nur als Ausnahme von einer Sperre.

### Kann ich die Standard-Richtlinie ändern?

Nein. Die Karte **Firewall-Optionen** zeigt die Werte nur an. Du steuerst die Firewall ausschließlich über eigene Regeln.

### Kann ich ausgehende Mails über Port 25, 465 oder 587 verschicken?

Nicht ohne Freischaltung. Die drei Systemregeln sperren diese Ports zum Schutz vor Spam. Per [Support-Ticket](/tutorials/general/create-support-ticket) lassen sie sich freischalten. Für einen eigenen Mailserver brauchst Du außerdem einen passenden Reverse-DNS-Eintrag, siehe [IP-Adressen und Reverse DNS verwalten](/tutorials/rootserver/dashboard/manage-ip-addresses-and-reverse-dns).

### Ersetzt die Firewall in der Verwaltung UFW oder die Windows-Firewall?

Nein, beide arbeiten unabhängig voneinander. Damit ein Dienst erreichbar ist, darf ihn keine der beiden sperren. Mehr dazu unter [UFW installieren](/tutorials/rootserver/basic-configuration/install-ufw) und [Windows Firewall freischalten](/tutorials/rootserver/windows/open-windows-firewall-ports).

### Wie viele Regeln kann ich anlegen?

Bis zu 50 eigene Regeln pro Server. Ist das Limit erreicht, fasse Regeln zusammen, z.B. mehrere Ports in einer Regel mit `80,443`.

## Nächste Schritte

- [VNC-Konsole nutzen](/tutorials/rootserver/dashboard/use-vnc-console)
- [SSH-Zugang absichern](/tutorials/rootserver/basic-configuration/secure-ssh-access)
- [IP-Adressen und Reverse DNS verwalten](/tutorials/rootserver/dashboard/manage-ip-addresses-and-reverse-dns)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket). Nenne dabei die Server-ID und die betroffenen Regeln.
