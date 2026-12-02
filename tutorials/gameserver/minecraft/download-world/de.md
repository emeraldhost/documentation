---
slug: "welt-herunterladen"
language: "de"
title: "So lädst Du die Welt Deines Minecraft Java Edition Servers herunter"
description: "Welt von einem Minecraft Java Edition Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt herunterladen"
sort: 9
related: ["gameserver/minecraft/disable-nether", "gameserver/minecraft/disable-locator-bar", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/fix-server-crashes"]
---

Du kannst die Welt Deines Servers jederzeit auf Deinen PC herunterladen, zum Beispiel als zusätzliche Sicherung, zum Archivieren oder um sie auf einen anderen Server zu übertragen.

## Welt über die Seite Welten herunterladen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und wähle in der linken Seitenleiste **Welten**. Dort siehst Du alle Welten auf Deinem Server.

2. **Herunterladen wählen**\
   Öffne das Menü (**…**) in der Zeile der Welt und wähle **Herunterladen**. Es öffnet sich der Download-Dialog der Welt, für die Welt `world` z.B. mit dem Titel **world herunterladen**.

   ![Seite „Welten“ mit dem geöffneten Menü der Welt world, der Eintrag „Herunterladen“ ist markiert](images/01-welten-menue.webp)

3. **Archiv erstellen**\
   Klicke auf **Archiv erstellen**. Wir packen die Welt in ein Archiv im Format `.tar.gz`. Solange das Archiv gepackt wird, zeigt der Dialog **Archiv wird erstellt**.

   ![Dialog „world herunterladen“ mit dem Hinweis auf save-all, der Button „Archiv erstellen“ ist markiert](images/02-world-herunterladen.webp)

4. **Archiv herunterladen**\
   Ist das Archiv fertig, zeigt der Dialog den Dateinamen unter **Archiv**, die **Größe** und unter **Link**, wie lange das Archiv noch verfügbar ist („Gilt noch …“). Klicke auf **Herunterladen**, der Download startet in Deinem Browser.

> [!NOTE]
> **Server muss nicht gestoppt sein**\
> Läuft Dein Server, steckt im Archiv der Stand der letzten Speicherung. Für einen ganz frischen Stand gibst Du vorher `save-all` in der [Konsole](/tutorials/gameserver/use-console) ein, darauf weist Dich auch der Dialog hin.

> [!NOTE]
> Nether und Ende gehören zu ihrer Welt und werden mit ihr heruntergeladen.

> [!IMPORTANT]
> Das Archiv steht 30 Minuten lang bereit. Danach ist es nicht mehr verfügbar und Du erstellst bei Bedarf ein neues.

## Alternative: Welt per SFTP herunterladen

1. **Server stoppen**\
   Stoppe Deinen Minecraft Java Edition Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in den Hauptordner Deines Servers, dort liegt auch der Welt-Ordner.

4. **Welt-Ordner herunterladen**\
   Lade den Welt-Ordner vollständig auf Deinen PC herunter, standardmäßig heißt er `world`. Betreibst Du mehrere Welten parallel, lade jeden der Welt-Ordner einzeln herunter.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!TIP]
> Welche Welt aktuell geladen wird, siehst Du in der Datei `server.properties` im Hauptordner Deines Servers oder auf der Seite **Welten**. Der Eintrag `level-name=` gibt den Namen des Welt-Ordners an:
>
> ```text
> level-name=world
> ```

> [!TIP]
> **Welt wieder einspielen**\
> Möchtest Du die Welt später wieder auf einen Server übertragen, folge der Anleitung [Welt hochladen](/tutorials/gameserver/minecraft/upload-world).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/minecraft/create-backup).
