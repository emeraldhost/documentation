---
slug: "sftp-verbindung-herstellen"
language: "de"
title: "So stellst Du eine SFTP-Verbindung mit Deinem Gameserver her"
description: "Schritt-für-Schritt-Anleitung, wie Du Dich per SFTP mit Deinem Server verbindest, um Dateien zu bearbeiten, hochzuladen oder zu löschen"
tags: []
date: "2025-06-24"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "SFTP-Verbindung herstellen"
sort: 6
related: ["gameserver/use-file-browser", "gameserver/create-backup", "gameserver/create-database", "general/teams/manage-roles-and-permissions"]
---

Mit einer **SFTP-Verbindung** greifst Du über ein Programm auf Deinem Computer auf alle Dateien Deines Gameservers zu. SFTP ist eine verschlüsselte Dateiübertragung und eignet sich besonders für große Dateien oder viele Dateien auf einmal, z.B. eine komplette Welt oder ein Modpack.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:13](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=73s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Die Zugangsdaten siehst Du nur mit dem Team-Recht **SFTP-Zugangsdaten ansehen**. Fehlt es Dir, steht an ihrer Stelle der Hinweis „Die SFTP-Zugangsdaten sind für Deine Rolle nicht freigegeben.“ Ein neues Passwort erzeugen darf nur, wer das Recht **SFTP-Passwort zurücksetzen** hat. Mehr dazu unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Zugangsdaten ablesen und verbinden

1. **Dashboard öffnen**\
   Öffne Dein Dashboard und wähle Deinen Server aus.

2. **Datei-Browser öffnen**\
   Klicke in der Verwaltung Deines Servers in der linken Seitenleiste auf **Datei-Browser**.

3. **Zugangsdaten ablesen**\
   Ganz oben findest Du vier Karten mit Deinen SFTP-Zugangsdaten: **FTP Server**, **FTP Port** (z.B. `2022`), **FTP Benutzername** und **FTP Passwort**. Auf dem Smartphone tippst Du zuerst auf **FTP-Zugangsdaten**, um die Karten aufzuklappen. Mit einem Klick auf einen Wert kopierst Du ihn in die Zwischenablage.

4. **Passwort anzeigen**\
   Das Passwort ist verdeckt. Klicke auf das Augen-Symbol in der Karte **FTP Passwort**, um es anzuzeigen.

   ![Die vier Karten „FTP Server“ (sftp://game.emerald.game:2022), „FTP Port“ (2022), „FTP Benutzername“ und „FTP Passwort“; markiert ist in der Karte „FTP Passwort“ das verdeckte Passwort mit dem Augen-Symbol daneben](images/01-sftp-zugangsdaten.webp)

5. **SFTP-Programm öffnen**\
   Öffne ein SFTP-Programm Deiner Wahl, zum Beispiel [FileZilla](https://filezilla-project.org/) oder [WinSCP](https://winscp.net/index.php).

6. **Zugangsdaten einfügen**\
   Wähle im Programm als Protokoll SFTP und füge dort die Zugangsdaten ein:

   - **Server:** Die Adresse aus der Karte **FTP Server**.
   - **Benutzername:** Der Wert aus der Karte **FTP Benutzername**.
   - **Passwort:** Der Wert aus der Karte **FTP Passwort**.
   - **Port:** Der Wert aus der Karte **FTP Port**, z.B. `2022`.

   Die Karte **FTP Server** zeigt die Adresse in der Form `sftp://game.emerald.game:2022`. Akzeptiert Dein Programm diese Form nicht, trägst Du als Server nur den Hostnamen ohne `sftp://` und ohne `:2022` ein, im Beispiel also `game.emerald.game`.

7. **Dateien verwalten**\
   Jetzt kannst Du auf alle Dateien Deines Servers zugreifen, sie bearbeiten, löschen oder neue Dateien hochladen.

> [!IMPORTANT]
> Auch wenn die Karten „FTP“ heißen: Die Verbindung läuft über SFTP und nicht über den Port `21`. Verwendest Du FTP oder einen anderen Port, schlägt die Anmeldung fehl.

## Neues SFTP-Passwort erzeugen

Brauchst Du ein neues Passwort, z.B. weil jemand die alten Zugangsdaten nicht mehr kennen soll, erzeugst Du es direkt im **Datei-Browser**.

> [!WARNING]
> Es gibt ein gemeinsames SFTP-Passwort für alle Gameserver in Deinem Team. Erzeugst Du ein neues, ist das bisherige für alle Gameserver im Team sofort ungültig. Alle, die per SFTP auf einen Server des Teams zugreifen, müssen ihre gespeicherten Zugangsdaten danach aktualisieren.

1. **Dialog öffnen**\
   Klicke oben rechts in der Karte **FTP Passwort** auf das Symbol **FTP-Passwort neu generieren**. Es öffnet sich der Dialog **FTP-Passwort neu generieren**.

2. **Bestätigen**\
   Klicke auf **Neu generieren**. Nach kurzer Zeit erscheint die Meldung „Passwort erfolgreich neu generiert“.

   ![Dialog „FTP-Passwort neu generieren“ mit dem Hinweis, dass das bisherige Passwort für alle Gameserver im Team ungültig wird, und markiertem Button „Neu generieren“](images/02-ftp-passwort-neu-generieren.webp)

3. **Programm aktualisieren**\
   Trage das neue Passwort in Deinem SFTP-Programm ein.

> [!TIP]
> Für kleinere Änderungen brauchst Du kein SFTP-Programm: Im [Datei-Browser](/tutorials/gameserver/use-file-browser) kannst Du Dateien auch direkt im Dashboard bearbeiten und hochladen.
