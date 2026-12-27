---
slug: "nameserver-und-dnssec-aendern"
language: "de"
title: "So änderst Du die Nameserver Deiner Domain und richtest DNSSEC ein"
description: "Eigene Nameserver eintragen, auf die EmeraldHost-Nameserver zurücksetzen und DNSSEC-Schlüssel für Deine Domain hinterlegen"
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
short_title: "Nameserver und DNSSEC"
sort: 8
related: ["domains/manage-dns-records", "domains/transfer-domain-away", "domains/about-dns-records", "domains/connect-server-to-domain"]
---

Die **Nameserver** sind die Server, die im Internet beantworten, wohin Deine Domain zeigt. Standardmäßig nutzt Deine Domain die Nameserver von EmeraldHost, dann pflegst Du Deine DNS-Einträge direkt in der Verwaltung Deiner Domain. Verwaltest Du Deine DNS-Einträge lieber bei einem anderen DNS-Anbieter, trägst Du dessen Nameserver ein und kannst die Domain dort zusätzlich mit **DNSSEC** absichern.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:54](https://www.youtube.com/watch?v=vB7jXxc9GpE&t=54s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=vB7jXxc9GpE

## Voraussetzungen

- Du brauchst in Deinem Team die Berechtigung **Nameserver**. Sie gilt auch für DNSSEC. Mehr zu Rollen erfährst Du unter [Rollen und Berechtigungen verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- Die Domain darf nicht abgelaufen, in der Wiederherstellung oder gesperrt sein. In diesen Zuständen lassen sich Nameserver und DNSSEC nicht ändern.

## Aktuelle Nameserver ansehen

Öffne im Dashboard den Tab **Domain** und klicke auf Deine Domain. In der **Übersicht** findest Du rechts die Box **Nameserver**. Dort stehen die Nameserver, die für Deine Domain eingetragen sind. Ein Klick auf einen Eintrag kopiert ihn.

Nutzt Deine Domain die Standard-Nameserver, stehen in der Box die Nameserver von EmeraldHost.

## Eigene Nameserver eintragen

1. **Dialog öffnen**\
   Klicke in der Box **Nameserver** oben rechts auf das Menü mit den drei Punkten und wähle **Bearbeiten**. Alternativ öffnest Du oben das Dropdown **Aktionen** und wählst **Nameserver bearbeiten**. Es öffnet sich der Dialog **Nameserver konfigurieren**.

   ![Box „Nameserver“ mit geöffnetem Drei-Punkte-Menü und markiertem Eintrag „Bearbeiten“; darunter „Zurücksetzen“](images/01-nameserver-bearbeiten-menue.webp)

2. **Nameserver eintragen**\
   Trag in **Nameserver 1** und **Nameserver 2** die Hostnamen der Nameserver ein, die Dir Dein DNS-Anbieter nennt, z.B. `ns1.emerald.game` und `ns2.emerald.game`. Zwei Nameserver sind Pflicht.

   ![Dialog „Nameserver konfigurieren“ mit den eingetragenen Nameservern ns1.emerald.game und ns2.emerald.game (1, Schritt 2), dem Button „Nameserver hinzufügen“ (2, Schritt 3) und „Speichern“ (3, Schritt 4)](images/02-nameserver-konfigurieren.webp)

3. **Weitere Nameserver hinzufügen**\
   Brauchst Du mehr, klicke auf **Nameserver hinzufügen**. Insgesamt sind bis zu vier Nameserver möglich. Zusätzliche Felder entfernst Du über das Papierkorb-Symbol daneben.

4. **Speichern**\
   Klicke auf **Speichern**. Der Button ist erst aktiv, wenn sich Deine Eingabe von den gespeicherten Nameservern unterscheidet.

Nach dem Speichern beantworten die neuen Nameserver die DNS-Anfragen für Deine Domain. Deine DNS-Einträge pflegst Du dann beim Anbieter dieser Nameserver. Laut Dialog kann es bis zu 48 Stunden dauern, bis die Änderung weltweit angekommen ist.

> [!WARNING]
> Sind bei Deiner Domain DNSSEC-Schlüssel hinterlegt, werden sie mit jedem Nameserver-Wechsel bei der Registry entfernt. Signiert auch Dein neuer Anbieter die Zone, hinterlegst Du seinen Schlüssel danach neu, wie weiter unten im Abschnitt **DNSSEC-Schlüssel hinzufügen** beschrieben.

Klappt die Änderung nicht, zeigt das Dashboard eine Fehlermeldung und Du bekommst zusätzlich eine Benachrichtigung.

## Auf die Standard-Nameserver zurücksetzen

Möchtest Du wieder die Nameserver von EmeraldHost nutzen, setzt Du Deine Domain zurück:

1. **Zurücksetzen wählen**\
   Klicke in der Box **Nameserver** auf das Menü mit den drei Punkten und wähle **Zurücksetzen**. Nutzt Deine Domain bereits die Standard-Nameserver, ändert das Zurücksetzen nichts.

2. **Bestätigen**\
   Im Dialog **Nameserver zurücksetzen?** klickst Du auf **Zurücksetzen**.

> [!CAUTION]
> Beim Zurücksetzen gehen Deine DNS-Konfigurationen über die externen Nameserver verloren. Die Einträge, die Du brauchst, richtest Du danach in der Verwaltung neu ein. Hinterlegte DNSSEC-Schlüssel werden ebenfalls bei der Registry entfernt. Auch der Button **Auf Standard zurücksetzen** im Dialog **Nameserver konfigurieren** setzt die Nameserver zurück, dort allerdings sofort und ohne weitere Rückfrage.

Wie Du danach Einträge anlegst, erfährst Du unter [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records).

## Was ist DNSSEC?

DNSSEC signiert die DNS-Antworten Deiner Domain. Resolver, also die Server, die DNS-Anfragen für Geräte im Internet auflösen, prüfen diese Signatur über eine Vertrauenskette, die bei der Registry beginnt. Dafür hinterlegst Du dort den öffentlichen Schlüssel Deiner Zone.

DNSSEC kannst Du hier nur mit eigenen Nameservern einrichten. Für die EmeraldHost-Nameserver bieten wir DNSSEC derzeit nicht an. Den Stand siehst Du in der Box **Nameserver** in der Zeile **DNSSEC**:

| Anzeige | Bedeutung |
| --- | --- |
| **Aktiv** | Mindestens ein Schlüssel ist hinterlegt. |
| **Inaktiv** | Deine Domain nutzt eigene Nameserver, aber es ist kein Schlüssel hinterlegt. |
| **Nicht verfügbar** | Deine Domain nutzt die EmeraldHost-Nameserver, DNSSEC ist damit nicht möglich. |
| **Prüfen** | Deine Domain nutzt die EmeraldHost-Nameserver, bei der Registry sind aber noch Schlüssel hinterlegt. Entferne sie, sonst können validierende Resolver Deine Domain nicht auflösen. |

Bietet die Registry Deiner Domainendung kein DNSSEC an, steht an dieser Stelle **Kein DNSSEC für diese Endung**.

## DNSSEC-Schlüssel hinzufügen

Den Schlüssel bekommst Du von Deinem DNS-Anbieter: Er signiert die Zone und zeigt Dir den DNSKEY-Eintrag des Key Signing Keys (Flags `257`). Einen DS-Eintrag brauchst Du nicht, das Dashboard berechnet ihn aus dem DNSKEY.

1. **DNSSEC öffnen**\
   Klicke in der Box **Nameserver** auf die Zeile **DNSSEC**. Es öffnet sich der Dialog **DNSSEC**.

   ![Box „Nameserver“ mit markierter Zeile „DNSSEC“ im Zustand „Inaktiv“](images/03-dnssec-zeile.webp)

2. **Schlüssel hinzufügen**\
   Klicke auf **Schlüssel hinzufügen**. Es öffnet sich der Dialog **DNSSEC-Schlüssel hinzufügen**.

   ![Dialog „DNSSEC“ einer Domain ohne Schlüssel mit markiertem Button „Schlüssel hinzufügen“](images/04-dnssec-schluessel-hinzufuegen.webp)

3. **Algorithmus wählen**\
   Wähle unter **Algorithmus** denselben Algorithmus, den Dein DNS-Anbieter für die Zone nutzt. Die Felder **Flags** (`257 (KSK)`) und **Protokoll** (`3 (DNSSEC)`) sind fest vorgegeben.

   ![Dialog „DNSSEC-Schlüssel hinzufügen“ mit Algorithmus 15 ED25519 (1, Schritt 3), dem eingefügten öffentlichen Schlüssel (2, Schritt 4) und den daraus berechneten Werten Key-Tag und DS-Digest (SHA-256) (3, Schritt 5)](images/05-dnssec-schluessel-eintragen.webp)

4. **Schlüssel einfügen**\
   Füge unter **Öffentlicher Schlüssel** den Base64-Schlüssel oder den ganzen DNSKEY-Eintrag ein.

5. **Werte vergleichen**\
   Das Dashboard zeigt Dir zum Schlüssel den **Key-Tag** und den **DS-Digest (SHA-256)**. Vergleiche beide mit den Angaben Deines DNS-Anbieters.

6. **Hinzufügen**\
   Klicke auf **Hinzufügen**.

> [!CAUTION]
> Hinterlege nur einen Schlüssel, mit dem Deine Zone bereits signiert ist. Ein falscher Schlüssel macht Deine Domain für validierende Resolver unerreichbar, denn die meisten Registries prüfen ihn nicht. Bei `.de`-Domains prüft DENIC, ob der Schlüssel auf allen Nameservern veröffentlicht ist, und lehnt die Änderung sonst ab. In diesem Fall bekommst Du eine Benachrichtigung.

Wie viele Schlüssel die Registry annimmt, siehst Du im Dialog, z.B. „1 von 3 Schlüsseln hinterlegt“. Über das Fragezeichen oben rechts im Dialog **DNSSEC** öffnest Du eine kurze Hilfe zu DNSSEC.

## Schlüssel wechseln oder DNSSEC abschalten

- **Schlüssel wechseln**\
  Füge zuerst den neuen Schlüssel hinzu und entferne den alten erst, wenn der neue aktiv ist.
- **Einen Schlüssel entfernen**\
  Klicke im Dialog **DNSSEC** beim Schlüssel auf das Papierkorb-Symbol und bestätige im Dialog **Schlüssel entfernen?** mit **Entfernen**. Ist es der letzte Schlüssel, wird DNSSEC damit für Deine Domain deaktiviert.
- **DNSSEC ganz abschalten**\
  Klicke auf **DNSSEC deaktivieren** und bestätige im Dialog **DNSSEC deaktivieren?** mit **Deaktivieren**. Alle Schlüssel werden bei der Registry gelöscht. Steht die Zeile auf **Prüfen**, heißt der Button **Schlüssel entfernen**.

> [!IMPORTANT]
> Ein Transfer oder ein Wechsel der Nameserver kann bei einer signierten Domain zu Validierungsfehlern führen. Schalte DNSSEC deshalb vorher ab und danach beim neuen Anbieter wieder ein. Änderst Du die Nameserver hier im Dashboard, entfernen wir die Schlüssel automatisch.

> [!TIP]
> Möchtest Du Deine Domain zu einem anderen Anbieter umziehen, hilft Dir die Anleitung [Domain zu einem anderen Anbieter umziehen](/tutorials/domains/transfer-domain-away). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
