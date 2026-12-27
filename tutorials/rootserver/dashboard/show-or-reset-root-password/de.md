---
slug: "root-passwort-anzeigen-oder-neu-setzen"
language: "de"
title: "So zeigst Du das Root-Passwort Deines Rootservers an oder setzt es neu"
description: "Das Root-Passwort Deines Rootservers in der Verwaltung anzeigen, kopieren und ein neues, zufälliges Passwort erzeugen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Root-Passwort anzeigen oder neu setzen"
sort: 3
related: ["rootserver/basic-configuration/change-root-password", "rootserver/dashboard/use-vnc-console", "rootserver/dashboard/manage-ssh-keys", "rootserver/linux/connect-to-linux-server"]
---

Das **Root-Passwort** brauchst Du, um Dich als Administrator an Deinem Rootserver anzumelden, z.B. per SSH oder über die VNC-Konsole. Root ist unter Linux der Benutzer mit allen Rechten. Du findest das Passwort in der Verwaltung und kannst dort jederzeit ein neues, zufälliges Passwort erzeugen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:30](https://www.youtube.com/watch?v=w6-gGOYewME&t=30s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

## Root-Passwort anzeigen und kopieren

1. **Übersicht öffnen**\
   Öffne die Verwaltung Deines Rootservers. Du landest in der **Übersicht**.

2. **Zeile finden**\
   In der Box **Server Informationen** steht die Zeile **Root-Passwort**. Das Passwort ist zunächst verdeckt.

   ![Karte „Server Informationen“ mit markierter Zeile „Root-Passwort“: das verdeckte Passwort, daneben das Augen-Symbol „Passwort anzeigen“ und das Symbol „Passwort neu generieren“](images/01-root-passwort-anzeigen.webp)

3. **Passwort anzeigen**\
   Klicke auf das Augen-Symbol **Passwort anzeigen**. Mit **Passwort verbergen** verdeckst Du es wieder.

4. **Passwort kopieren**\
   Klicke auf das Passwort selbst, um es in die Zwischenablage zu kopieren.

Unter Linux meldest Du Dich mit dem Benutzer `root` an, unter Windows mit `Administrator`.

> [!NOTE]
> Die Zeile **Root-Passwort** siehst Du nur, wenn Du im Team das Recht **Root-Passwort anzeigen und zurücksetzen** hast. Ohne dieses Recht fehlt sie in den **Server Informationen**.

## Neues Passwort erzeugen

1. **Dialog öffnen**\
   Klicke in der Zeile **Root-Passwort** auf das Symbol mit den zwei Pfeilen im Kreis (**Passwort neu generieren**). Es öffnet sich der Dialog **Passwort neu generieren**.

2. **Hinweis lesen**\
   Der Dialog weist Dich darauf hin, dass das alte Passwort ungültig wird. Halte einen sicheren Ort bereit, z.B. einen Passwortmanager.

3. **Passwort erzeugen**\
   Klicke auf **Passwort neu generieren**. Die Verwaltung erzeugt ein zufälliges Passwort mit 16 Zeichen und setzt es direkt in Deinem laufenden Server für den Benutzer `root`.

   ![Dialog „Passwort neu generieren“ mit dem Hinweis, dass das alte Passwort ungültig wird, und markiertem Button „Passwort neu generieren“](images/02-passwort-neu-generieren.webp)

4. **Ergebnis prüfen**\
   Bei Erfolg erscheint die Meldung „Passwort neu generiert“ und das Passwort steht unter **Neues Passwort** im Dialog sowie in den **Server Informationen**. Speichere es sicher ab.

> [!WARNING]
> Achte auf die Meldung nach dem Klick. Erscheint „Passwort-Rotation fehlgeschlagen“, wurde nichts geändert und Dein bisheriges Passwort gilt weiter, auch wenn der Dialog trotzdem ein Passwort anzeigt.

## Voraussetzungen für ein neues Passwort

- **Der Server läuft**\
  Das Passwort wird im laufenden Betriebssystem gesetzt. Ist der Server gestoppt, schlägt das fehl.
- **Der QEMU Guest Agent ist aktiv**\
  Das ist ein kleines Programm im Betriebssystem Deines Servers, über das die Verwaltung das Passwort setzt. Fehlt er, z.B. weil Du ein eigenes System von einem ISO installiert oder den Agent entfernt hast, funktioniert **Passwort neu generieren** nicht.
- **Keine andere Aktion läuft**\
  Während z.B. ein Backup oder eine Neuinstallation läuft, wird die Anfrage abgelehnt. Ist Dein Server abgelaufen oder gesperrt, geht es ebenfalls nicht.
- **Ein Linux-System**\
  **Passwort neu generieren** setzt das Passwort für den Benutzer `root`. Auf einem Windows-Server ändert es das Passwort von `Administrator` nicht. Ändere es dort im System selbst.

## Verwaltung und Passwort im System

Die Verwaltung kennt nur das Passwort, das sie selbst gesetzt hat. Änderst Du das Root-Passwort direkt auf dem Server, z.B. mit `passwd` wie in [Root-Passwort ändern](/tutorials/rootserver/basic-configuration/change-root-password) beschrieben, zeigt die Verwaltung weiterhin das alte Passwort an.

| Weg | Wo es passiert | Was die Verwaltung anzeigt |
| --- | --- | --- |
| **Passwort neu generieren** | Verwaltung, zufälliges Passwort | Das neue Passwort |
| `passwd` im System | Auf dem Server, eigenes Passwort | Weiterhin das alte Passwort |

> [!IMPORTANT]
> Bei einer Neuinstallation bekommt Dein Server das Passwort, das unter **Root-Passwort** in der Verwaltung steht, nicht ein Passwort, das Du vorher im System geändert hast. Mehr dazu unter [Betriebssystem neu installieren oder wechseln](/tutorials/rootserver/dashboard/reinstall-operating-system).

> [!TIP]
> Noch sicherer als ein Passwort ist die Anmeldung mit SSH-Schlüsseln. Wie Du sie im Dashboard hinterlegst, erfährst Du unter [SSH-Schlüssel hinterlegen](/tutorials/rootserver/dashboard/manage-ssh-keys). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
