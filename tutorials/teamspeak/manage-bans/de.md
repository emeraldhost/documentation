---
slug: "bans-aufheben"
language: "de"
title: "So hebst Du Bans auf Deinem TeamSpeak-Server auf"
description: "Gebannte Nutzer Deines TeamSpeak-Servers im Dashboard ansehen und Bans aufheben, damit sie sich wieder verbinden können"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Bans aufheben"
sort: 4
related: ["teamspeak/overview-and-settings", "teamspeak/create-privilege-key", "teamspeak/create-and-restore-backups"]
---

Ein **Ban** sperrt einen Nutzer von Deinem TeamSpeak-Server aus, z.B. über seine IP-Adresse oder seine Identität. Auf der Seite **Bans** in der Verwaltung siehst Du alle aktiven Bans Deines Servers und hebst sie mit wenigen Klicks wieder auf, wenn jemand zurück auf Deinen Server darf.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:40](https://www.youtube.com/watch?v=HBYagU8C3Xk&t=160s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HBYagU8C3Xk

> [!NOTE]
> Neue Bans legst Du nicht im Dashboard an, sondern im TeamSpeak-Client. Das Dashboard zeigt die Bans an und hebt sie auf.

## Voraussetzungen

- Dein TeamSpeak-Server läuft. Die Liste wird live von Deinem Server geladen.
- In Deinem Team hast Du das Recht **Sperren (Bans)**.

## Bans ansehen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines TeamSpeak-Servers.

2. **Bans öffnen**\
   Klicke in der linken Seitenleiste auf **Bans**.

   ![Seitenleiste des TeamSpeak-Servers mit der Gruppe „Verwaltung“ und markiertem Eintrag „Bans“ (1)](images/02-bans-oeffnen.webp)

3. **Liste prüfen**\
   Die Tabelle zeigt alle aktiven Bans. Bei vielen Einträgen hilft Dir das Suchfeld **Bans durchsuchen...**.

   ![Ban-Liste mit drei aktiven Bans, einer davon dauerhaft („Niemals“), und markiertem Suchfeld „Bans durchsuchen...“ (1)](images/03-bans-liste.webp)

| Spalte | Bedeutung |
| --- | --- |
| **Ziel** | Wen der Ban trifft: eine IP-Adresse, eine Identität (UID oder myTeamSpeak-ID) oder einen Nutzernamen. |
| **Grund** | Der Grund, der beim Bannen angegeben wurde. |
| **Erstellt von** | Wer den Ban vergeben hat. |
| **Erstellt** | Wann der Ban vergeben wurde. |
| **Läuft ab** | Wann der Ban von selbst endet. **Niemals** bedeutet, dass der Ban dauerhaft gilt, bis Du ihn aufhebst. |

Unter **Erstellt** und **Läuft ab** steht die Zeit relativ, z.B. „vor 2 Tagen“ oder „morgen“. Fährst Du mit der Maus darüber, siehst Du das genaue Datum mit Uhrzeit.

> [!WARNING]
> Zeigt die Seite **Keine Bans**, obwohl Du sicher bist, dass es welche gibt, ist Dein Server vermutlich gerade nicht erreichbar, z.B. weil er gestoppt ist. Prüfe in der **Übersicht**, ob er läuft, und lade die Seite danach neu.

## Ban aufheben

1. **Menü öffnen**\
   Klicke in der Zeile des Bans rechts auf das Menü (**…**) und wähle **Löschen**.

   ![Ban-Liste mit geöffnetem Menü des Bans „Ruhestörer“ und markiertem Eintrag „Löschen“ (1)](images/04-ban-loeschen.webp)

2. **Ban prüfen**\
   Es öffnet sich der Dialog **Ban löschen**. Er zeigt Dir noch einmal **Ziel**, **Grund** und **Erstellt von**, damit Du den richtigen Ban aufhebst.

   ![Dialog „Ban löschen“ mit markierten Angaben Ziel, Grund und Erstellt von des Bans (1)](images/05-ban-pruefen.webp)

3. **Aufheben bestätigen**\
   Klicke auf **Ban löschen**. Du erhältst die Meldung „Der Bann wurde aufgehoben.“ Der Nutzer kann Deinem Server ab sofort wieder beitreten.

> [!IMPORTANT]
> Ein aufgehobener Ban lässt sich nicht wiederherstellen. Soll der Nutzer doch gesperrt bleiben, musst Du ihn im TeamSpeak-Client erneut bannen.

Ist Dein Server gesperrt, kannst Du keine Bans aufheben. Ist er abgelaufen, leitet Dich die Seite **Bans** zur **Übersicht** zurück, bis Du ihn verlängert hast.

> [!TIP]
> Wie Du Admin-Rechte vergibst, damit Du im TeamSpeak-Client Nutzer bannen kannst, erfährst Du unter [Admin-Rechte per Token vergeben](/tutorials/teamspeak/create-privilege-key). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
