---
slug: "server-mit-domain-verbinden"
language: "de"
title: "So verbindest Du Deinen Server mit Deiner Domain"
description: "Gameserver, Rootserver oder TeamSpeak-Server mit einem Klick über Server verbinden an Deine Domain oder eine Subdomain anbinden"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server verbinden"
sort: 6
related: ["domains/manage-dns-records", "domains/dns-records/minecraft-server", "domains/dns-records/teamspeak-server", "gameserver/change-subdomain"]
---

Mit **Server verbinden** machst Du Deinen Gameserver, Rootserver oder TeamSpeak-Server unter Deiner eigenen Domain erreichbar, z.B. unter `play.emerald.game` statt unter einer IP-Adresse. Die nötigen DNS-Einträge legen wir dabei automatisch für Dich an, Du musst sie nicht von Hand eintragen.

## Voraussetzungen

- Eine aktive Domain bei EmeraldHost, die unsere Nameserver nutzt (in der **Übersicht** steht in der Box **Nameserver** dann **Standard-Nameserver aktiv**).
- Der Server gehört zum selben Team wie die Domain und ist nicht abgelaufen.
- Das Teamrecht **DNS-Einträge** und das Recht, den Server zu öffnen.

## Server verbinden

1. **DNS-Einträge öffnen**\
   Öffne die Verwaltung Deiner Domain und klicke in der linken Seitenleiste auf **DNS-Einträge**.

2. **Dialog öffnen**\
   Klicke oben rechts auf **Server verbinden**. Es öffnet sich der Dialog **Server verbinden**.

   ![DNS-Einträge einer Domain mit markiertem Button „Server verbinden“](images/01-server-verbinden-button.webp)

3. **Server auswählen**\
   Wähle unter **Server** den Server aus, den Du verbinden willst. Die Liste ist nach Gameservern, Rootservern und TeamSpeak-Servern gruppiert und zeigt zu jedem Server Standort und Adresse. Über **Server suchen...** findest Du ihn schneller. Gesperrte Server sind mit **Gesperrt** markiert.

   ![Geöffnete Serverliste im Dialog „Server verbinden“ mit dem Suchbegriff „Pixelschmiede“ im markierten Feld „Server suchen...“ (1) und den Treffern Pixelschmiede Survival in der Gruppe Gameserver und Pixelschmiede Voice in der Gruppe TeamSpeak, jeweils mit Standort und Adresse](images/02-serverliste.webp)

4. **Subdomain festlegen**\
   Trag unter **Subdomain** den vorderen Teil der Adresse ein, z.B. `play` für `play.emerald.game`. Willst Du die Domain selbst verbinden, also `emerald.game`, trag `@` ein. Lässt Du das Feld leer, verwenden wir den Vorschlag, der grau im Feld steht. Er wird aus dem Namen Deines Servers gebildet.

   ![Dialog „Server verbinden“ mit dem ausgewählten Gameserver „Pixelschmiede Survival“ (1), der Subdomain „play“ (2) und dem Button „Verbinden“ (3)](images/03-server-und-subdomain.webp)

5. **Verbinden**\
   Klicke auf **Verbinden**. Es erscheint die Meldung „Server erfolgreich verbunden.“ und die neuen Einträge stehen in der Liste.

6. **Verbindung testen**\
   Warte einige Minuten und verbinde Dich dann im Spiel oder im TeamSpeak-Client mit der neuen Adresse, z.B. `play.emerald.game`.

> [!NOTE]
> Den Button **Server verbinden** siehst Du nur, wenn in Deinem Team mindestens ein Server ist, den Du verbinden kannst, und wenn Deine Domain schon mindestens einen DNS-Eintrag hat. Ist die Liste der DNS-Einträge leer, lege zuerst über **DNS-Eintrag erstellen** einen Eintrag an (siehe [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records)).

### Regeln für die Subdomain

Die Subdomain ist entweder `@` oder ein einzelner Name aus Buchstaben, Ziffern und Bindestrichen, höchstens 63 Zeichen lang. Punkte sind nicht erlaubt, `play.mc` geht also nicht. Ein Bindestrich darf nicht am Anfang oder Ende stehen.

## Welche Einträge angelegt werden

![DNS-Tabelle nach dem Verbinden: der SRV-Eintrag „_minecraft._tcp.play“ und der A-Eintrag „play“ mit TTL 300s, bei beiden steht in der markierten Spalte „Verbunden mit“ der Gameserver „Pixelschmiede Survival“ (1)](images/04-verbunden-mit.webp)

| Server | Angelegte Einträge |
| --- | --- |
| Minecraft Server (Java Edition und Bedrock Edition) | A-Eintrag (und AAAA bei IPv6) für die Subdomain sowie ein SRV-Eintrag `_minecraft._tcp` mit dem Port Deines Servers |
| TeamSpeak-Server | A-Eintrag (und AAAA bei IPv6) sowie ein SRV-Eintrag `_ts3._udp` mit dem Port Deines Servers |
| FiveM Server | A-Eintrag (und AAAA bei IPv6) sowie ein SRV-Eintrag `_cfx._udp` mit dem Port Deines Servers |
| Alle anderen Gameserver und Rootserver | Nur der A-Eintrag (und AAAA bei IPv6) |

Alle Einträge haben eine TTL von `300` Sekunden. Der SRV-Eintrag sagt dem Spiel bzw. dem TeamSpeak-Client, unter welchem Port Dein Server läuft. Deshalb reicht bei diesen Servern die Adresse ohne Port.

> [!TIP]
> Bei Servern ohne SRV-Eintrag zeigt die Domain nur auf die IP-Adresse. Nutzt Dein Server nicht den Standard-Port des Spiels, gib beim Verbinden zusätzlich den Port an, z.B. `play.emerald.game:27015`.

In der Spalte **Verbunden mit** der DNS-Einträge siehst Du bei jedem dieser Einträge den Namen Deines Servers. Ein Klick darauf öffnet die Verwaltung des Servers.

### Was später automatisch passiert

- Zieht Dein Gameserver auf einen anderen Host um und bekommt dabei eine neue IP-Adresse oder einen neuen Port, passen wir die verbundenen Einträge automatisch an.
- Wird der Server gelöscht, entfernen wir die verbundenen Einträge ebenfalls.

## Fehlermeldungen

| Meldung | Was Du tun kannst |
| --- | --- |
| „Dieser Server ist mit derselben Subdomain bereits mit dieser Domain verbunden.“ | Die Verbindung besteht schon. Wähle eine andere Subdomain, wenn Du eine zweite Adresse willst. |
| „Für „play.emerald.game“ existiert bereits ein A-Eintrag (…). Lösche ihn zuerst oder wähle eine andere Subdomain.“ | Unter diesem Namen gibt es schon einen Eintrag. Lösche ihn unter **DNS-Einträge** oder nimm eine andere Subdomain. |
| „Für diese Subdomain existiert bereits eine Weiterleitung …“ | Auf dem Namen liegt eine Weiterleitung. Lösche sie unter **Weiterleitungen** oder wähle eine andere Subdomain. |
| „Der Server wurde nur teilweise verbunden …“ | Ein Teil der Einträge wurde angelegt, ein anderer nicht. Die Meldung nennt beide. Lege den fehlenden Eintrag von Hand an oder lösche die angelegten Einträge und versuche es erneut. |
| „Keine verbindbaren Server gefunden.“ | In Deinem Team gibt es keinen Server, den Du verbinden kannst, z.B. weil alle abgelaufen sind oder in einem anderen Team liegen. |

## Verbindung wieder lösen

Einen eigenen Button zum Trennen gibt es nicht. Lösche stattdessen unter **DNS-Einträge** die Einträge, bei denen unter **Verbunden mit** Dein Server steht: den A-Eintrag, einen eventuellen AAAA-Eintrag und den SRV-Eintrag. Öffne dazu in der Zeile das Menü (**…**) und wähle **Löschen**.

> [!WARNING]
> Sobald Du die Einträge löschst, ist Dein Server unter der Domain nicht mehr erreichbar. Spieler müssen sich dann wieder über die IP-Adresse oder eine andere Adresse verbinden.

## Ohne Server verbinden

Läuft Dein Server nicht bei EmeraldHost oder in einem anderen Team, legst Du die Einträge von Hand an. Wie das für einzelne Spiele geht, zeigen diese Anleitungen:

- [Domain mit einem Minecraft Server verknüpfen](/tutorials/domains/dns-records/minecraft-server)
- [Domain mit einem FiveM Server verknüpfen](/tutorials/domains/dns-records/fivem-server)
- [Domain mit einem TeamSpeak Server verknüpfen](/tutorials/domains/dns-records/teamspeak-server)

> [!TIP]
> Du hast keine eigene Domain? Deine Gameserver bekommen bei uns auch eine eigene Subdomain. Wie Du sie änderst, erfährst Du unter [Subdomain ändern](/tutorials/gameserver/change-subdomain).

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
