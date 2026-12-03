---
slug: "dns-eintraege-erklaert"
language: "de"
title: "DNS-Einträge"
description: "DNS steht für „Domain Name System“ und ist ein System, das genutzt wird, um Domainnamen wie „www.emerald.game“ in IP-Adressen wie „169.254.169.254“ umzuwandeln."
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-03"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "DNS-Einträge"
sort: 5
related: ["domains/nis2-domain-verification", "domains/manage-dns-records"]
---

## Was sind DNS-Einträge?

DNS steht für „Domain Name System“ und ist ein System, das genutzt wird, um Domainnamen wie `www.emerald.game` in IP-Adressen wie `169.254.169.254` umzuwandeln. DNS-Einträge sind spezielle Informationen, die in einem DNS-Server gespeichert werden und die diese Umwandlung ermöglichen. Sie enthalten verschiedene Informationen, die einem Computer oder einem anderen Gerät helfen, eine Verbindung mit einem bestimmten Server oder einer bestimmten Website herzustellen.

Ein DNS-Eintrag besteht aus einem Typ, einem Namen, einem Wert und einer TTL:

- Der **Typ** legt fest, was für eine Information der Eintrag enthält, z.B. `A` für eine IPv4-Adresse.
- Der **Name** sagt, für welchen Domainnamen der Eintrag gilt. `@` steht für die Domain selbst, z.B. `emerald.game`, `www` für `www.emerald.game`.
- Der **Wert** ist das, worauf der Eintrag zeigt. Bei einem A-Eintrag ist das eine IP-Adresse wie `169.254.169.254`, bei anderen Typen z.B. ein Hostname oder ein Text.
- Die **TTL** (Time to Live) sagt anderen Servern, wie viele Sekunden sie sich den Eintrag merken dürfen, bevor sie ihn neu abfragen.

## Arten von DNS-Einträgen

Bei EmeraldHost kannst Du für Deine Domain diese Typen anlegen:

- A-Einträge: Diese weisen einer Domain einen IPv4-Adresswert zu.
- AAAA-Einträge: Diese weisen einer Domain einen IPv6-Adresswert zu.
- CNAME-Einträge: Diese weisen einer Domain einen anderen Domainnamen als Alias zu. Für die Domain selbst (`@`) ist ein CNAME nicht erlaubt.
- ALIAS-Einträge: Diese funktionieren wie ein CNAME, sind aber auch für die Domain selbst (`@`) erlaubt.
- MX-Einträge: Diese weisen einem Domainnamen einen Mailserver zu. Über die Priorität legst Du fest, welcher Mailserver zuerst genutzt wird: Je niedriger die Zahl, desto eher.
- TXT-Einträge: Diese können für verschiedene Zwecke verwendet werden, wie zum Beispiel zum Speichern von SPF- oder DKIM-Informationen für E-Mail-Authentifizierung oder zur Bestätigung Deiner Domain bei einem anderen Dienst.
- SRV-Einträge: Diese dienen dazu, Informationen über die verfügbaren Dienste und Server eines bestimmten Domainnamens bereitzustellen, z.B. unter welchem Port ein Minecraft- oder TeamSpeak-Server läuft.
- NS-Einträge: Diese geben eine Subdomain an andere Nameserver ab.
- PTR-Einträge: Diese zeigen von einem Namen auf einen Hostnamen (Reverse-Eintrag).
- CAA-Einträge: Diese legen fest, welche Zertifizierungsstellen SSL-Zertifikate für Deine Domain ausstellen dürfen.

Bei EmeraldHost sind für die TTL Werte von `300` (5 Minuten) bis `604800` (7 Tage) erlaubt. Beim Anlegen eines Eintrags ist `3600` (1 Stunde) vorausgefüllt.

Insgesamt sind DNS-Einträge eine wichtige Komponente des Internets, da sie es ermöglichen, dass Geräte miteinander kommunizieren können, ohne dass wir uns die komplizierten IP-Adressen merken müssen. Ohne DNS-Einträge wäre es für uns Menschen sehr schwierig, Websites zu besuchen oder E-Mails zu versenden.

## DNS-Einträge bei EmeraldHost

Wie Du DNS-Einträge für Deine Domain bei EmeraldHost anlegst, bearbeitest und löschst, erklärt [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records). Willst Du einen Gameserver, Rootserver oder TeamSpeak-Server mit Deiner Domain verbinden, legt **Server verbinden** die nötigen Einträge für Dich an, siehe [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain).

> [!NOTE]
> Die DNS-Einträge, die Du bei EmeraldHost pflegst, gelten nur, solange Deine Domain unsere Nameserver nutzt. Hast Du eigene Nameserver eingetragen, pflegst Du Deine DNS-Einträge bei dem Anbieter dieser Nameserver. Mehr dazu unter [Nameserver ändern und DNSSEC einrichten](/tutorials/domains/change-nameservers-and-dnssec).
