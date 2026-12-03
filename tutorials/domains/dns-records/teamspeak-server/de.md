---
slug: "teamspeak-server"
language: "de"
title: "So verknüpfst Du Deine Domain mit einem TeamSpeak Server"
description: "Domain mit einem TeamSpeak Server verknüpfen"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "TeamSpeak Server"
sort: 3
related: ["domains/connect-server-to-domain", "domains/dns-records/fivem-server", "domains/dns-records/minecraft-server"]
---

Du kannst Deinen TeamSpeak Server über eine eigene Domain erreichbar machen, sodass Nutzer sich z.B. über `ts.emerald.game` oder `emerald.game` verbinden können, statt über eine IP-Adresse.

> [!TIP]
> **Schneller mit Server verbinden**\
> Läuft Dein TeamSpeak Server bei EmeraldHost im selben Team wie Deine Domain, musst Du nichts von Hand eintragen. Mit **Server verbinden** auf der Seite **DNS-Einträge** legen wir den A-Eintrag und den SRV-Eintrag automatisch an. Wie das geht, erfährst Du unter [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain). Die Schritte unten brauchst Du, wenn Dein Server woanders läuft oder Du die Einträge selbst anlegen willst.

## Voraussetzungen

- Eine Domain bei EmeraldHost
- Die IP-Adresse und den Port Deines TeamSpeak Servers (findest Du in der **Verwaltung** Deines Servers)

## Mit Subdomain verbinden (z.B. ts.emerald.game)

1. **DNS-Einträge öffnen**\
   Öffne die Verwaltung Deiner Domain und klicke in der linken Seitenleiste auf **DNS-Einträge**.

2. **A-Eintrag erstellen**\
   Klicke auf **DNS-Eintrag erstellen** und fülle den Dialog so aus:

   | Feld | Wert |
   |------|------|
   | **Record-Typ** | **A Record (IPv4)** |
   | **Name** | `ts` |
   | **Wert** | Die IP-Adresse Deines Servers |

   Klicke auf **Erstellen**.

   ![Dialog „DNS-Eintrag erstellen“ mit Record-Typ „A Record (IPv4)“ (1) sowie Name „ts“ und der IP-Adresse des TeamSpeak Servers als Wert (2)](images/01-a-eintrag-erstellen.webp)

3. **SRV-Eintrag erstellen**\
   Klicke erneut auf **DNS-Eintrag erstellen** und lege einen SRV-Eintrag an, damit TeamSpeak den richtigen Port findet:

   | Feld | Wert |
   |------|------|
   | **Record-Typ** | **SRV Record** |
   | **Service** | `_ts3` |
   | **Protokoll** | **UDP** |
   | **Domain** | `ts` |
   | **Priorität** | `0` |
   | **Gewichtung** | `5` |
   | **Port** | Der Port Deines TeamSpeak Servers |
   | **Ziel** | `ts.emerald.game` |

   Klicke auf **Erstellen**. Den Punkt am Ende des Ziels ergänzen wir automatisch.

   ![Dialog „DNS-Eintrag erstellen“ mit einem SRV-Eintrag für den TeamSpeak Server: Service „_ts3“ (1), Protokoll UDP, Domain „ts“, Priorität 0, Gewichtung 5, Port 9988 (2) und das Ziel ts.emerald.game (3)](images/02-srv-eintrag-erstellen.webp)

4. **Verbindung testen**\
   Warte einige Minuten, bis die DNS-Änderungen aktiv sind, und verbinde Dich in TeamSpeak mit `ts.emerald.game`.

## Ohne Subdomain verbinden (z.B. emerald.game)

1. **DNS-Einträge öffnen**\
   Öffne die Verwaltung Deiner Domain und klicke in der linken Seitenleiste auf **DNS-Einträge**.

2. **A-Eintrag erstellen**\
   Klicke auf **DNS-Eintrag erstellen** und fülle den Dialog so aus:

   | Feld | Wert |
   |------|------|
   | **Record-Typ** | **A Record (IPv4)** |
   | **Name** | `@` |
   | **Wert** | Die IP-Adresse Deines Servers |

   Klicke auf **Erstellen**.

3. **SRV-Eintrag erstellen**\
   Klicke erneut auf **DNS-Eintrag erstellen** und lege einen SRV-Eintrag an, damit TeamSpeak den richtigen Port findet:

   | Feld | Wert |
   |------|------|
   | **Record-Typ** | **SRV Record** |
   | **Service** | `_ts3` |
   | **Protokoll** | **UDP** |
   | **Domain** | leer lassen |
   | **Priorität** | `0` |
   | **Gewichtung** | `5` |
   | **Port** | Der Port Deines TeamSpeak Servers |
   | **Ziel** | `emerald.game` |

   Klicke auf **Erstellen**. Den Punkt am Ende des Ziels ergänzen wir automatisch.

4. **Verbindung testen**\
   Warte einige Minuten, bis die DNS-Änderungen aktiv sind, und verbinde Dich in TeamSpeak mit `emerald.game`.

> [!NOTE]
> DNS-Änderungen können bis zu 48 Stunden dauern, bis sie weltweit aktiv sind. In der Regel sind sie aber innerhalb weniger Minuten verfügbar.

> [!TIP]
> Falls Dein TeamSpeak Server den Standard-Port `9987` verwendet, reicht der A-Eintrag allein aus. Der SRV-Eintrag wird nur benötigt, wenn Dein Server einen anderen Port verwendet.
