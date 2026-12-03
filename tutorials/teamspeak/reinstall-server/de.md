---
slug: "server-neu-installieren"
language: "de"
title: "So installierst Du Deinen TeamSpeak-Server neu"
description: "Einen TeamSpeak-Server komplett neu installieren, vorher ein Backup sichern und danach Admin-Rechte und Einstellungen zurückholen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server neu installieren"
sort: 7
related: ["teamspeak/create-and-restore-backups", "teamspeak/create-privilege-key", "teamspeak/overview-and-settings"]
---

Mit einer **Neuinstallation** setzt Du Deinen TeamSpeak-Server komplett auf den Auslieferungszustand zurück. Das ist sinnvoll, wenn Du ganz von vorne anfangen möchtest, z.B. weil Rechte und Gruppen so verstellt sind, dass Du sie nicht mehr reparieren kannst.

> [!CAUTION]
> Bei einer Neuinstallation werden alle Channels, Gruppen und Einstellungen unwiderruflich gelöscht. Erstelle vorher ein Backup, damit Du bei Bedarf zum alten Stand zurückkannst. Wie das geht, erfährst Du unter [TeamSpeak-Backups erstellen und wiederherstellen](/tutorials/teamspeak/create-and-restore-backups).

## Was bei einer Neuinstallation passiert

Dein bisheriger virtueller TeamSpeak-Server wird gelöscht und unter derselben Adresse neu angelegt.

| Wird gelöscht | Bleibt erhalten |
| --- | --- |
| Alle Channels | Die Adresse mit Port |
| Alle Servergruppen, Rechte und Gruppenzuordnungen | Die Anzahl Deiner gebuchten Slots |
| Servername, Willkommensnachricht und Sicherheitsstufe | Deine Laufzeit |
| Alle Tokens und Bans | Deine Backups |

Nach der Neuinstallation trägt Dein Server wieder seinen Standardnamen. Deine Nutzer können sich weiterhin mit derselben Adresse verbinden.

## Voraussetzungen

- In Deinem Team hast Du das Recht **Server neu installieren**.
- Dein Server ist weder abgelaufen noch gesperrt. In diesen Fällen ist **Neu installieren** ausgegraut.

## Server neu installieren

1. **Backup erstellen**\
   Klicke in der linken Seitenleiste auf **Backups** und erstelle ein Backup vom aktuellen Stand.

2. **Neuinstallation öffnen**\
   Öffne rechts in der Kopfzeile das Dropdown **Aktionen** und wähle **Neu installieren**. Es öffnet sich der Dialog **TeamSpeak Server neu installieren**.

   ![Kopfzeile des TeamSpeak-Servers mit geöffnetem Dropdown „Aktionen“ und markiertem Eintrag „Neu installieren“ (1)](images/02-neuinstallation-oeffnen.webp)

3. **Hinweis lesen**\
   Der Dialog weist Dich darauf hin, dass alle Daten unwiderruflich verloren gehen und die Aktion nicht rückgängig gemacht werden kann.

4. **Neuinstallation bestätigen**\
   Klicke auf **Ja, neu installieren**, oder auf **Abbrechen**, um nichts zu verändern. Du erhältst die Meldung „Dein TeamSpeak-Server wird neu installiert. Das kann ein paar Minuten dauern.“

   ![Dialog „TeamSpeak Server neu installieren“ mit dem Warnhinweis und markierter Schaltfläche „Ja, neu installieren“ (1)](images/04-neuinstallation-bestaetigen.webp)

Der Inhaber des Teams wird benachrichtigt, sobald die Neuinstallation abgeschlossen oder fehlgeschlagen ist. Erscheint stattdessen „Die Neuinstallation konnte nicht gestartet werden. Versuch es gleich noch einmal.“, warte einen Moment und versuche es erneut.

## Nach der Neuinstallation

1. **Status prüfen**\
   Schau in der Kopfzeile oder in der **Übersicht** nach, ob Dein Server **Läuft**. Steht dort **Offline**, klicke auf **Starten**.

2. **Admin-Rechte holen**\
   Da alle Gruppenzuordnungen gelöscht wurden, hast Du zunächst keine Admin-Rechte mehr. Erstelle unter **Tokens** einen neuen Token für die Gruppe „Server Admin“ und löse ihn im TeamSpeak-Client ein. Wie das geht, erfährst Du unter [Admin-Rechte per Token vergeben](/tutorials/teamspeak/create-privilege-key).

3. **Alten Stand zurückholen oder neu einrichten**\
   Möchtest Du Channels, Gruppen und Rechte zurück, stelle unter **Backups** Dein Backup wieder her. Sonst richtest Du den Server neu ein und passt unter **Einstellungen** Servername, Willkommensnachricht und Sicherheitsstufe an.

> [!IMPORTANT]
> Nach einer Neuinstallation ist der automatische Start Deines Servers ausgeschaltet. Wird die TeamSpeak-Software auf dem Hostsystem neu gestartet, z.B. nach einer Wartung, bleibt Dein Server deshalb aus. Zeigt er **Offline**, starte ihn über **Starten** in der Kopfzeile.

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
