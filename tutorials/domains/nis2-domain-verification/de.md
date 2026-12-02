---
slug: "nis2-inhaberverifizierung"
language: "de"
title: "NIS2 – Inhaberverifizierung von Domains"
description: "Warum Deine Domain nach NIS2 verifiziert werden muss und wie Du die Bestätigung abschließt"
tags: []
date: "2026-07-28"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "NIS2 – Inhaberverifizierung"
sort: 10
related: ["domains/about-dns-records", "domains/manage-domain-contacts"]
---

Seit Inkrafttreten der EU-Richtlinie **NIS2** müssen die Kontaktdaten von Domaininhabern überprüft werden. Du erhältst dazu einmalig eine E-Mail mit einem Bestätigungslink, den Du anklicken musst. Bestätigst Du nicht fristgerecht, wird Deine Domain vorübergehend **deaktiviert** – sie wird aber **nicht gelöscht** und nach der Bestätigung automatisch wieder freigeschaltet.

## Was ist NIS2 und warum betrifft es meine Domain?

NIS2 ist eine Richtlinie der Europäischen Union, die die Cybersicherheit in Europa stärken soll. Ein Teil davon betrifft Domains: Vergabestellen (Registries) und Domainanbieter (Registrare) sind verpflichtet, **korrekte und überprüfte Daten** zu den Inhabern von Domains vorzuhalten.

Für Dich als Kunde bedeutet das konkret: Die E-Mail-Adresse, die als Inhaberkontakt Deiner Domain hinterlegt ist, muss nachweislich erreichbar sein. Genau das wird mit der Inhaberverifizierung überprüft.

Wir wickeln Domains über unseren Registrar **InterNetX** ab. Die Verifizierungs-E-Mail wird deshalb über dessen System versendet und der Bestätigungslink verweist auf die Domain `domain-robot.org`.

> [!NOTE]
> Die Verifizierung ist eine gesetzliche Anforderung und lässt sich nicht abwählen oder überspringen. Sie ist für Dich kostenlos.

## Wer ist betroffen?

Die Verifizierung betrifft **alle Domains** – unabhängig von:

- der **Endung** (z.B. `.de`, `.com`, `.net`, `.eu`)
- der **Laufzeit** Deiner Domain
- dem **Zeitpunkt der Registrierung** (sowohl neue als auch bestehende Domains)

Du musst die hinterlegte E-Mail-Adresse **einmalig** bestätigen – nicht bei jeder Verlängerung.

> [!NOTE]
> **Mehrere Domains?**\
> Die Bestätigung gilt für **alle Deine Domains**, bei denen diese E-Mail-Adresse als Inhaberkontakt hinterlegt ist. Du musst sie also nur einmal durchführen und nicht für jede Domain einzeln wiederholen.
>
> Behalte die **Fristen** trotzdem im Blick: Sie können sich je nach Domain unterscheiden. Bestätige deshalb möglichst früh, damit keine Deiner Domains in ihre Frist läuft.

> [!TIP]
> Prüfe vorab, ob die bei Deiner Domain hinterlegte E-Mail-Adresse noch aktuell und für Dich erreichbar ist. Nur an diese Adresse wird die Verifizierungs-E-Mail versendet.

## Hinweis in Deinem Dashboard

Ist für eine Domain eine Bestätigung offen, siehst Du das auch in Deinem Dashboard:

- In der Domainliste steht beim Status **Bestätigung nötig** oder nach Ablauf der Frist **Abgeschaltet**.
- In der Verwaltung der Domain erscheint oben der Hinweis **Bestätigung des Domaininhabers erforderlich** mit der Frist und den verbleibenden Tagen. Nach Ablauf der Frist lautet er **Diese Domain ist abgeschaltet**.

Der Hinweis nennt Dir außerdem Absender und Betreff der Verifizierungs-E-Mail, wann sie zuletzt an den Domain-Kontakt verschickt wurde und ob eine Zustellung fehlgeschlagen ist. In diesem Fall prüfst Du die E-Mail-Adresse, die als Domain-Kontakt hinterlegt ist. Wie Du Domain-Kontakte änderst, erfährst Du unter [Domain-Kontakte verwalten](/tutorials/domains/manage-domain-contacts).

### Verifizierungs-E-Mail erneut senden

Findest Du die E-Mail nicht mehr, forderst Du sie direkt im Hinweis neu an:

1. **Verwaltung öffnen**\
   Öffne im Dashboard den Tab **Domain** und klicke auf die betroffene Domain.

2. **E-Mail anfordern**\
   Klicke im Hinweis auf **Bestätigungs-E-Mail erneut senden**. Der Registrar schickt die E-Mail dann erneut an die Adresse des Inhaber-Kontakts.

   ![Hinweis „Bestätigung des Domaininhabers erforderlich“ in der Domainverwaltung mit Frist, Absender und Betreff der E-Mail und markiertem Button „Bestätigungs-E-Mail erneut senden“](images/01-hinweis-bestaetigung-erforderlich.webp)

Das funktioniert auch, wenn die Domain bereits abgeschaltet oder abgelaufen ist. Du brauchst dafür in Deinem Team die Berechtigung **Domain öffnen**. Eine E-Mail deckt alle Domains ab, bei denen derselbe Kontakt hinterlegt ist. Nach dem Senden kannst Du für diesen Kontakt erst nach 15 Minuten eine weitere E-Mail anfordern, bis dahin ist der Button ausgeblendet.

## So schließt Du die Verifizierung ab

1. **Postfach öffnen**\
   Öffne das Postfach der E-Mail-Adresse, die als Inhaberkontakt Deiner Domain hinterlegt ist (z.B. `deine-email@emerald.game`).

2. **E-Mail suchen**\
   Suche nach der Verifizierungs-E-Mail von `do-not-reply@domain-robot.org`. Der Betreff kann unterschiedlich ausfallen – zum Beispiel:

   ```text
   emerald.game - Inhaber-Verifizierung
   emerald.game - Owner Verification
   Handlungsbedarf – Verifizierung des Domaininhabers
   Action required – Domain owner verification
   ```

   Suche deshalb am besten nach dem **Absender** statt nach dem Betreff. Sieh auch im **Spam-** bzw. **Junk-Ordner** nach – dort landen solche Nachrichten häufig.

3. **Echtheit prüfen**\
   Vergewissere Dich, dass die E-Mail echt ist. Die Merkmale dafür findest Du im Abschnitt [Woran erkenne ich, dass die Mail echt ist?](#woran-erkenne-ich-dass-die-mail-echt-ist).

4. **Link öffnen**\
   Klicke auf den Bestätigungslink in der E-Mail. Er führt Dich auf eine Seite unter `domain-robot.org`.

5. **Bestätigung abschließen**\
   Bestätige dort Deine Kontaktdaten. Anschließend erhältst Du eine Rückmeldung, dass die Verifizierung erfolgreich war.

> [!WARNING]
> Führe die Bestätigung innerhalb der Frist durch, die in der E-Mail als Datum genannt ist (z.B. `TT.MM.JJJJ`). Danach wird Deine Domain automatisch deaktiviert.
>
> Die Frist kann sich **je nach Domain unterscheiden**. Verlass Dich deshalb nicht auf einen festen Zeitraum, sondern sieh in der E-Mail nach. Hast Du mehrere Domains, bestätige am besten direkt nach Erhalt der ersten E-Mail – damit sind alle Deine Domains abgedeckt.

## Woran erkenne ich, dass die Mail echt ist?

Weil solche E-Mails oft für Phishing gehalten werden, hier die wichtigsten Merkmale einer **echten** Verifizierungs-E-Mail:

- **Als Absender steht `do-not-reply@domain-robot.org`.**
- **Der Link verweist auf `domain-robot.org`.** Das ist das System unseres Registrars InterNetX. Fahre mit der Maus über den Link (ohne zu klicken), um das Ziel in Deinem E-Mail-Programm anzuzeigen.
- **Deine konkrete Domain wird genannt** (z.B. `emerald.game`) – je nach Betreff-Variante erst in der E-Mail selbst.
- **Es werden niemals Zahlungsdaten abgefragt** – weder Kreditkarte, noch Bankverbindung oder PayPal-Zugang.
- **Es wird niemals nach einem Passwort gefragt** – weder nach Deinem EmeraldHost-Passwort noch nach einem anderen Zugang.
- **Es hängt keine Datei an**, die Du öffnen sollst.

> [!CAUTION]
> **Vorsicht bei Phishing**\
> Wirst Du in einer angeblichen Verifizierungs-E-Mail nach **Zahlungsdaten**, **Passwörtern** oder einer **sofortigen Zahlung** gefragt, handelt es sich nicht um unsere E-Mail. Klicke in diesem Fall keine Links an und melde Dich bei unserem Support.

> [!NOTE]
> **Unsicher?**\
> Klicke im Zweifel nichts an und wende Dich an unseren [Support](https://emeraldhost.de/de/support). Wir prüfen für Dich, ob für Deine Domain tatsächlich eine Verifizierung offen ist.

## Was passiert, wenn ich die Frist verpasse?

Wird die Verifizierung nicht rechtzeitig abgeschlossen, wird die Domain **deaktiviert**. Das bedeutet:

- Deine Website und die zugehörigen E-Mail-Adressen sind **nicht mehr erreichbar**.
- Die Domain bleibt aber **weiterhin registriert** und **wird nicht gelöscht**. Sie geht Dir also nicht verloren und wird auch nicht anderweitig vergeben.

So bekommst Du die Domain wieder online:

1. **Verifizierung nachholen**\
   Bestätige die Kontaktdaten über den Link in der Verifizierungs-E-Mail. Findest Du die E-Mail nicht mehr, klicke in der Verwaltung der Domain auf **Bestätigungs-E-Mail erneut senden**, wie im Abschnitt [Verifizierungs-E-Mail erneut senden](#verifizierungs-e-mail-erneut-senden) beschrieben.

2. **Automatische Reaktivierung abwarten**\
   Nach erfolgreicher Bestätigung wird die Domain automatisch wieder aktiviert. Du musst nichts weiter tun.

> [!NOTE]
> **Domain noch nicht erreichbar?**\
> Nach der Reaktivierung kann es bis zu **24 Stunden** dauern, bis Deine Domain wieder überall erreichbar ist. Grund dafür ist die Zwischenspeicherung von DNS-Daten (DNS-Caching) bei Internetanbietern weltweit. In der Regel geht es deutlich schneller.

## Support kontaktieren

Melde Dich bei unserem [Support](https://emeraldhost.de/de/support), wenn:

- Deine hinterlegten **Daten unvollständig** oder nicht mehr aktuell sind,
- Du **keine Verifizierungs-E-Mail** erhalten hast,
- der **Bestätigungslink abgelaufen** ist oder nicht funktioniert,
- Du über **Bestätigungs-E-Mail erneut senden** keinen **neuen Verifizierungslink** bekommst,
- Du Dir **unsicher** bist, ob eine E-Mail echt ist,
- Deine Domain **deaktiviert** wurde und Du Hilfe bei der Reaktivierung brauchst.

Damit wir Dir schnell helfen können, gib bitte an:

- die betroffene **Domain** (z.B. `emerald.game`)
- die hinterlegte **E-Mail-Adresse** (z.B. `deine-email@emerald.game`)
