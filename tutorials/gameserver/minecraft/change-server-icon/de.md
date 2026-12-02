---
slug: "server-icon-aendern"
language: "de"
title: "So änderst Du das Server-Icon auf einem Minecraft Java Edition Server"
description: "Das Server-Icon Deines Minecraft Java Edition Servers im Config-Editor hochladen oder entfernen"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server-Icon ändern"
sort: 24
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-motd", "gameserver/use-file-browser", "gameserver/minecraft/join-server"]
---

Das **Server-Icon** erscheint links neben Deinem Server in der Multiplayer-Liste. Ohne eigenes Bild zeigt Minecraft ein Standardbild. Ein eigenes Icon lädst Du im **Config-Editor** Deines Servers hoch, ohne die Datei selbst vorbereiten zu müssen.

## Server-Icon hochladen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Kategorie Server-Icon wählen**\
   Klicke links unter **Einstellungen** auf **Server-Icon**. Dort findest Du die Einstellung **Bild für die Serverliste** mit einer vergrößerten Vorschau und einer Vorschau in Originalgröße (64 × 64).

3. **Bild hochladen**\
   Klicke auf **Bild hochladen** und wähle eine Datei aus. Du kannst das Bild auch per Drag and Drop in das Feld ziehen. Erlaubt sind PNG und JPG.

   Minecraft braucht genau 64 × 64 Pixel. Ein Bild in einer anderen Größe schneidet der Config-Editor mittig quadratisch zu, skaliert es auf 64 × 64 Pixel und speichert es als PNG. Unter dem Dateinamen siehst Du dann z.B. „512 × 512 Pixel, wird auf 64 × 64 verkleinert“.

   ![Config-Editor, Karte „Server-Icon“ mit der Einstellung „Bild für die Serverliste“, der vergrößerten Vorschau und der Vorschau 64 × 64; der Button „Bild hochladen“ ist markiert](images/01-server-icon.webp)

4. **Änderung speichern**\
   Klicke unten in der Leiste **Ungespeicherte Änderungen** auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Lass unter **Beim Speichern** die Voreinstellung **Neu starten** ausgewählt und klicke auf **Stoppen, speichern und starten**.

Das Icon liest der Server nur beim Start. Wählst Du **Ohne Neustart**, erscheint das neue Icon erst nach dem nächsten Neustart. Ist Dein Server gestoppt, wird die Änderung direkt gespeichert und gilt beim nächsten Start. Mehr zu den Speicherarten findest Du in [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

> [!NOTE]
> Beim Speichern ersetzt das neue Bild die bisherige Datei `server-icon.png`. Möchtest Du Dein altes Icon behalten, lade es vorher über den [Datei-Browser](/tutorials/gameserver/use-file-browser) herunter.

> [!NOTE]
> Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**, sonst siehst Du den Eintrag in der Seitenleiste nicht.

## Server-Icon entfernen

1. **Kategorie Server-Icon öffnen**\
   Öffne im **Config-Editor** die Kategorie **Server-Icon**.

2. **Bild entfernen**\
   Klicke unter **Bild für die Serverliste** auf **Entfernen**. Die Vorschau zeigt danach **Kein eigenes Bild**.

3. **Änderung speichern**\
   Speichere die Änderung wie oben über **Prüfen und speichern**.

> [!WARNING]
> Beim Speichern wird die Datei `server-icon.png` im Hauptverzeichnis Deines Servers gelöscht. Möchtest Du Dein bisheriges Icon behalten, lade es vorher über den [Datei-Browser](/tutorials/gameserver/use-file-browser) herunter.

## Fehlermeldungen beim Hochladen

| Meldung | Ursache |
| ------- | ------- |
| „Das ist kein Bild. Wähle eine PNG- oder JPG-Datei.“ | Die gewählte Datei ist keine Bilddatei. |
| „Das Bild ist zu groß. Es darf höchstens 256 KB haben.“ | Die Datei ist größer als 10 MB, oder das fertige 64 × 64 PNG wäre größer als 256 KB. |
| „Das Bild ließ sich nicht lesen. Versuche es mit einer anderen Datei.“ | Dein Browser konnte die Datei nicht als Bild öffnen. |

## Icon per Datei-Browser oder SFTP hochladen

Das Icon liegt als Datei `server-icon.png` im Hauptverzeichnis Deines Servers. Du kannst diese Datei auch selbst über den [Datei-Browser](/tutorials/gameserver/use-file-browser) oder per [SFTP](/tutorials/gameserver/establish-sftp-connection) hochladen. In diesem Fall wandelt niemand das Bild für Dich um: Die Datei muss eine PNG-Datei mit genau 64 × 64 Pixeln sein und exakt `server-icon.png` heißen. Starte Deinen Server danach neu.

> [!TIP]
> Neben dem Icon zeigt die Serverliste auch Deine Servernachricht. Wie Du sie anpasst, erfährst Du in [MOTD ändern](/tutorials/gameserver/minecraft/change-motd).
