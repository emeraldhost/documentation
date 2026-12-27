---
slug: "dns-eintraege-verwalten"
language: "de"
title: "So verwaltest Du die DNS-Einträge Deiner Domain"
description: "DNS-Einträge Deiner Domain anlegen, bearbeiten und löschen: alle Record-Typen, ihre Felder, die TTL und typische Fehlermeldungen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "DNS-Einträge verwalten"
sort: 4
related: ["domains/about-dns-records", "domains/connect-server-to-domain", "domains/set-up-redirects", "domains/change-nameservers-and-dnssec"]
---

Auf der Seite **DNS-Einträge** legst Du fest, wohin Deine Domain zeigt: auf welchen Server, welchen Mailserver oder welchen anderen Dienst. Ein DNS-Eintrag (englisch Record) ist eine Zeile in der Zone Deiner Domain, z.B. „`www` zeigt auf die IP-Adresse `169.254.169.254`“. Was die einzelnen Typen bedeuten, erklärt Dir auch [DNS-Einträge](/tutorials/domains/about-dns-records).

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:15](https://www.youtube.com/watch?v=vB7jXxc9GpE&t=135s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=vB7jXxc9GpE

## Voraussetzungen

- Das Teamrecht **DNS-Einträge**.
- Deine Domain ist nicht abgelaufen und nicht in der Wiederherstellung (dann ist die Seite ausgegraut) und nicht gesperrt (dann siehst Du die Einträge, kannst aber nichts ändern). Mehr dazu unter [Domain-Übersicht und Status verstehen](/tutorials/domains/understand-domain-status).

> [!NOTE]
> Die Einträge auf dieser Seite gelten nur, solange Deine Domain unsere Nameserver nutzt. Das siehst Du in der **Übersicht** in der Box **Nameserver** an **Standard-Nameserver aktiv**. Hast Du eigene Nameserver eingetragen, pflegst Du Deine DNS-Einträge bei dem Anbieter dieser Nameserver.

## DNS-Einträge öffnen

![Seitenleiste der Domainverwaltung mit markiertem Eintrag „DNS-Einträge“](images/01-dns-eintraege-oeffnen.webp)

Die Seite erreichst Du auf zwei Wegen:

- Öffne die Verwaltung Deiner Domain und klicke in der linken Seitenleiste auf **DNS-Einträge**.
- Öffne in der Verwaltung das Dropdown **Aktionen** und wähle **DNS verwalten**.

Die Tabelle zeigt alle Einträge Deiner Domain:

| Spalte | Bedeutung |
| --- | --- |
| **Typ** | Der Record-Typ, z.B. `A` oder `MX`. |
| **Name** | Für welchen Namen der Eintrag gilt. `@` steht für die Domain selbst. |
| **Wert** | Wohin der Eintrag zeigt, z.B. eine IP-Adresse. |
| **Priorität** | Nur bei MX-Einträgen gefüllt. |
| **TTL** | Wie lange andere Server den Eintrag zwischenspeichern dürfen, in Sekunden, z.B. `3600s`. |
| **Verbunden mit** | Ob der Eintrag zu einem Server oder einer Weiterleitung gehört. Ein Klick auf den Servernamen öffnet dessen Verwaltung. **Weiterleitung (Auto-verwaltet)** heißt, dass eine Weiterleitung den Eintrag angelegt hat. |

Über das Feld **DNS-Einträge suchen...** filterst Du die Liste nach Name, Typ oder Wert.

## DNS-Eintrag erstellen

1. **Dialog öffnen**\
   Klicke oben rechts auf **DNS-Eintrag erstellen**. Hat Deine Domain noch keine Einträge, findest Du den Button in der Mitte der leeren Liste. Es öffnet sich der Dialog **DNS-Eintrag erstellen**.

   ![DNS-Einträge einer Domain mit markiertem Button „DNS-Eintrag erstellen“](images/02-dns-eintrag-erstellen.webp)

2. **Record-Typ wählen**\
   Wähle unter **Record-Typ** den Typ, z.B. **A Record (IPv4)**. Die Felder darunter passen sich dem Typ an.

   ![Dialog „DNS-Eintrag erstellen“ mit Record-Typ „A Record (IPv4)“ (1), den Feldern Name „www“, Wert 169.254.169.254 und TTL 3600 (2) und dem Button „Erstellen“ (3)](images/03-record-typ-und-felder.webp)

3. **Felder ausfüllen**\
   Trag Name, Wert und TTL ein. Welche Felder es bei welchem Typ gibt, zeigt die Tabelle unten.

4. **Eintrag speichern**\
   Klicke auf **Erstellen**. Es erscheint die Meldung „DNS-Eintrag erstellt. Änderungen können bis zu 48 Stunden dauern.“ Der Eintrag steht sofort in der Liste. Bis ihn alle Server im Internet kennen, kann es etwas dauern.

> [!TIP]
> Willst Du einen Gameserver, Rootserver oder TeamSpeak-Server mit Deiner Domain verbinden, musst Du die Einträge nicht von Hand anlegen. Das erledigt **Server verbinden** für Dich, siehe [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain).

## Record-Typen und ihre Felder

Die Typen heißen in der Auswahl auf Englisch, z.B. **A Record (IPv4)** oder **MX Record**.

| Typ | Wofür | Felder |
| --- | --- | --- |
| **A** | Zeigt auf eine IPv4-Adresse, z.B. `169.254.169.254`. | **Name**, **Wert**, **TTL** |
| **AAAA** | Zeigt auf eine IPv6-Adresse, z.B. `2001:db8::1`. | **Name**, **Wert**, **TTL** |
| **CNAME** | Macht einen Namen zum Alias eines anderen Namens, z.B. `www` auf `emerald.game`. | **Name**, **Ziel-Domain**, **TTL** |
| **ALIAS** | Wie CNAME, aber auch für die Domain selbst (`@`) erlaubt. | **Name**, **Ziel-Domain**, **TTL** |
| **MX** | Legt fest, welcher Mailserver E-Mails für Deine Domain annimmt. | **Domain**, **Mail-Server**, **Priorität**, **TTL** |
| **TXT** | Freier Text, z.B. für SPF, DKIM oder die Bestätigung Deiner Domain bei einem anderen Dienst. | **Name**, **TTL**, **Wert** |
| **SRV** | Sagt einem Programm, unter welchem Port und auf welchem Server ein Dienst läuft, z.B. ein Minecraft- oder TeamSpeak-Server. | **Service**, **Protokoll**, **Domain**, **Priorität**, **Gewichtung**, **Port**, **TTL**, **Ziel** |
| **NS** | Gibt eine Subdomain an andere Nameserver ab. | **Name**, **Wert**, **TTL** |
| **PTR** | Zeigt von einem Namen auf einen Hostnamen (Reverse-Eintrag). | **Name**, **Wert**, **TTL** |
| **CAA** | Legt fest, welche Zertifizierungsstellen SSL-Zertifikate für Deine Domain ausstellen dürfen. | **Name**, **Wert**, **TTL** |

### Das Feld Name

- `@` steht für die Domain selbst, z.B. `emerald.game`. Lässt Du das Feld leer, wird ebenfalls `@` daraus.
- Für eine Subdomain trägst Du nur den vorderen Teil ein, z.B. `www` für `www.emerald.game` oder `mail.sub` für `mail.sub.emerald.game`.
- `*` ist ein Platzhalter (Wildcard) für alle Subdomains, die keinen eigenen Eintrag haben.
- Erlaubt sind Buchstaben, Ziffern, Bindestriche und Unterstriche, z.B. `_dmarc` oder `selector._domainkey`. Jeder Teil zwischen zwei Punkten darf höchstens 63 Zeichen lang sein.

Fügst Du versehentlich den ganzen Namen ein, z.B. `_dmarc.emerald.game`, kürzen wir ihn automatisch auf `_dmarc`.

### Die TTL

Die TTL (Time to Live) sagt anderen Servern, wie viele Sekunden sie sich einen Eintrag merken dürfen, bevor sie ihn neu abfragen. Erlaubt sind Werte von `300` (5 Minuten) bis `604800` (7 Tage). Im Dialog ist `3600` (1 Stunde) vorausgefüllt.

> [!TIP]
> Planst Du einen Umzug, z.B. auf einen neuen Server, setze die TTL des Eintrags einige Zeit vorher auf `300`. Dann greift die neue Adresse nach der Änderung schneller.

### Besonderheiten einzelner Typen

- **MX**: Unter **Priorität** trägst Du eine Zahl von `0` bis `65535` ein. Je niedriger die Zahl, desto eher wird der Mailserver genutzt.
- **CNAME**, **ALIAS**, **MX**, **SRV**, **NS** und **PTR**: Hostnamen als Ziel speichern wir automatisch mit einem Punkt am Ende, z.B. `mail.emerald.game.`. Den Punkt musst Du nicht selbst eintragen.
- **TXT**: Der Wert darf bis zu 2048 Zeichen lang sein, damit passen auch lange DKIM-Schlüssel. Anführungszeichen um den Wert brauchst Du nicht, wir entfernen sie beim Speichern.
- **CAA**: Der Wert hat die Form `0 issue "letsencrypt.org"`. Erlaubt sind die Angaben `issue`, `issuewild` und `iodef`.
- **SRV**: Unter **Service** trägst Du den Dienst mit Unterstrich ein, z.B. `_minecraft`, unter **Protokoll** wählst Du **TCP**, **UDP** oder **TLS**. Ins Feld **Domain** kommt die Subdomain, für die der Eintrag gelten soll, z.B. `play`; für die Domain selbst lässt Du es leer. **Priorität**, **Gewichtung** und **Port** sind Zahlen von `0` bis `65535`. Unter **Ziel** steht der Hostname, auf dem der Dienst läuft. Unter **Vorschau:** siehst Du den fertigen Eintrag.

  ![SRV-Eintrag für einen Minecraft Server im Dialog „DNS-Eintrag erstellen“: Service „_minecraft“ (1), Protokoll TCP, Domain „play“, Port 25565 und die markierte Vorschau des fertigen Eintrags (2)](images/04-srv-eintrag-vorschau.webp)

**Beispiel SRV-Eintrag für einen Minecraft Server**

| Feld | Wert |
| --- | --- |
| **Service** | `_minecraft` |
| **Protokoll** | **TCP** |
| **Domain** | `play` |
| **Priorität** | `0` |
| **Gewichtung** | `5` |
| **Port** | Der Port Deines Servers |
| **Ziel** | `play.emerald.game` |

## Regeln, die beim Speichern geprüft werden

| Meldung oder Situation | Was dahintersteckt |
| --- | --- |
| Ungültiges IP-Format für A-Record bzw. AAAA-Record | Ein A-Eintrag braucht eine IPv4-Adresse, ein AAAA-Eintrag eine IPv6-Adresse. |
| Ungültiger CNAME-Record | Das Ziel ist kein gültiger Hostname, oder Du wolltest einen CNAME für `@` anlegen. Für die Domain selbst nutzt Du **ALIAS**. |
| „Unter diesem Namen gibt es schon andere Einträge. Ein CNAME-Eintrag muss allein stehen …“ | Ein CNAME darf nicht neben anderen Einträgen mit demselben Namen stehen. Lösche die anderen Einträge oder wähle einen anderen Namen. |
| „Unter diesem Namen gibt es schon einen CNAME-Eintrag …“ | Neben einem CNAME ist kein weiterer Eintrag mit demselben Namen möglich. |
| „Für diese Subdomain existiert bereits eine Weiterleitung …“ | Für den Namen gibt es eine Weiterleitung. Sie belegt ihn für A, AAAA, CNAME und ALIAS. |
| TTL außerhalb des erlaubten Bereichs | Die TTL liegt nicht zwischen `300` und `604800`. |
| Ungültiger Name | Der Name enthält Zeichen außer Buchstaben, Ziffern, Bindestrichen und Unterstrichen. |

## DNS-Eintrag bearbeiten

1. **Eintrag öffnen**\
   Klicke in der Tabelle auf die Zeile des Eintrags oder öffne rechts das Menü (**…**) und wähle **Bearbeiten**. Es öffnet sich der Dialog **DNS-Eintrag bearbeiten**.

   ![DNS-Tabelle mit geöffnetem Menü des A-Eintrags „mc“ und markiertem Eintrag „Bearbeiten“; darunter steht „Löschen“](images/05-eintrag-bearbeiten-menue.webp)

2. **Werte ändern**\
   Ändere Name, Wert oder TTL.

3. **Änderung speichern**\
   Klicke auf **Aktualisieren**. Der Button ist erst aktiv, wenn Du etwas geändert hast.

> [!IMPORTANT]
> Die Auswahl **Record-Typ** im Dialog **DNS-Eintrag bearbeiten** ändert den Typ nicht, gespeichert wird immer der bisherige Typ. Willst Du z.B. aus einem A-Eintrag einen CNAME machen, lösche den alten Eintrag und lege einen neuen an.

## DNS-Eintrag löschen

1. **Menü öffnen**\
   Öffne in der Zeile des Eintrags das Menü (**…**) und wähle **Löschen**.

2. **Löschen bestätigen**\
   Im Dialog **DNS-Eintrag löschen** siehst Du noch einmal den Namen des Eintrags. Klicke auf **Löschen**, um ihn zu entfernen, oder auf **Abbrechen**.

   ![Dialog „DNS-Eintrag löschen“ mit dem A-Eintrag „mc“ und markiertem Button „Löschen“](images/06-eintrag-loeschen-bestaetigen.webp)

> [!WARNING]
> Diese Aktion kann nicht rückgängig gemacht werden. Löschst Du einen Eintrag, den Deine Website, Deine E-Mails oder Dein Server brauchen, ist der Dienst unter dieser Adresse nicht mehr erreichbar. Notiere Dir den Wert vorher, damit Du den Eintrag bei Bedarf neu anlegen kannst.

## Nächste Schritte

- [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain)
- [Weiterleitungen einrichten](/tutorials/domains/set-up-redirects)
- [Nameserver ändern und DNSSEC einrichten](/tutorials/domains/change-nameservers-and-dnssec)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
