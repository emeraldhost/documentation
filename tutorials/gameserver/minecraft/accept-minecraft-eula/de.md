---
slug: "minecraft-eula-akzeptieren"
language: "de"
title: "So akzeptierst Du die Minecraft EULA auf Deinem Minecraft Java Edition Server"
description: "Die Minecraft EULA direkt im Dashboard oder über die Datei eula.txt im Datei-Browser akzeptieren"
tags: []
date: "2024-01-12"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Minecraft EULA akzeptieren"
sort: 1
related: ["gameserver/use-file-browser", "gameserver/use-console", "gameserver/minecraft/join-server", "gameserver/minecraft/change-version"]
---

Dein Minecraft Server startet erst, wenn die **Minecraft® EULA** akzeptiert ist. Das Dashboard erkennt die passende Meldung in der Konsole und bietet Dir an, die EULA mit einem Klick zu akzeptieren. Alternativ änderst Du die Datei `eula.txt` selbst im **Datei-Browser**.

## Voraussetzungen

- Du brauchst in Deinem Team die Rechte **Datei-Browser** und **Starten & Stoppen**. Mehr dazu unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## EULA im Dashboard akzeptieren

1. **Server starten**\
   Öffne die Verwaltung Deines Servers und klicke in der Kopfzeile auf **Starten**.

2. **Dialog abwarten**\
   Meldet Dein Server in der Konsole `You need to agree to the EULA in order to run the server`, öffnet sich automatisch der Dialog **Minecraft® EULA akzeptieren**. Das passiert auf jeder Seite der Verwaltung Deines Servers, solange der Server nicht läuft.

3. **EULA lesen**\
   Über den Link **Minecraft® EULA** im Dialog öffnest Du den Text der EULA in einem neuen Tab.

4. **EULA akzeptieren**\
   Klicke auf **Akzeptieren**. Damit stimmst Du der Minecraft® EULA zu. Das Dashboard schreibt `eula=true` in die Datei `eula.txt` und startet Deinen Server neu. Du siehst die Meldung „EULA akzeptiert“ mit dem Hinweis „Server wird neu gestartet...“.

   ![Dialog „Minecraft® EULA akzeptieren“ mit dem Hinweistext samt Link „Minecraft® EULA“ (1) und dem Button „Akzeptieren“ (2)](images/01-eula-dialog.webp)

Mit **Abbrechen** schließt Du den Dialog, ohne etwas zu ändern. Dein Server bleibt dann gestoppt.

> [!NOTE]
> Fehlt Dir eines der beiden Rechte, zeigt der Dialog nur den Hinweis „Der Server startet erst, wenn die Minecraft® EULA akzeptiert ist.“ und „Das kann nur jemand mit den passenden Rechten im Team erledigen. Sag dem Inhaber oder einem Admin Bescheid.“ Statt **Akzeptieren** gibt es dann nur **Schließen**.

## EULA im Datei-Browser akzeptieren

Erscheint der Dialog nicht, änderst Du die Datei von Hand.

1. **Datei-Browser öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Datei-Browser**.

2. **Datei öffnen**\
   Klicke im obersten Ordner doppelt auf die Datei `eula.txt`. Fehlt sie, starte Deinen Server einmal über **Starten**, dann legt er sie an. Es öffnet sich der Dialog **Datei bearbeiten** mit einem Code-Editor.

3. **Wert ändern**\
   Ändere die Zeile `eula=false` in `eula=true`.

4. **Datei speichern**\
   Klicke auf **Speichern** oder drücke `Ctrl+S`.

   ![Dialog „Datei bearbeiten“ mit der Datei eula.txt, die Zeile eula=true (1) und der Button „Speichern“ (2) sind markiert](images/02-eula-txt.webp)

5. **Server starten**\
   Klicke in der Kopfzeile auf **Starten**.

> [!TIP]
> Läuft Dein Server, kannst Du loslegen. Wie Du Dich verbindest, erfährst Du in [Minecraft Server beitreten](/tutorials/gameserver/minecraft/join-server). Mehr über den Editor und die übrigen Funktionen liest Du in [Datei-Browser nutzen](/tutorials/gameserver/use-file-browser).
