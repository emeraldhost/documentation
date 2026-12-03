---
slug: "fehlermeldungen-beim-serverstart-verstehen"
language: "de"
title: "So verstehst Du Fehlermeldungen beim Start Deines Gameservers"
description: "Hinweise der Verwaltung beim Serverstart verstehen und beheben: EULA, Java-Version, Arbeitsspeicher, Speicherplatz und gesperrte Aktionen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Startfehler verstehen"
sort: 16
related: ["gameserver/use-console", "gameserver/change-resources", "gameserver/use-config-editor", "gameserver/minecraft/fix-server-crashes"]
---

Startet Dein Gameserver nicht, steht der Grund fast immer in der **Konsole**. Für einige häufige Fehler liest die Verwaltung diese Ausgabe mit und zeigt Dir automatisch einen Dialog mit der Ursache und, wo möglich, einer direkten Lösung. Hier erfährst Du, welche Hinweise es gibt und was Du jeweils tun kannst.

## So funktionieren die automatischen Hinweise

Die Verwaltung beobachtet die Ausgabe Deines Servers, solange Du eine Seite der Verwaltung geöffnet hast. Erkennt sie eine bekannte Fehlermeldung und läuft der Server gerade nicht, öffnet sich ein Dialog. Du musst dafür nicht auf der Seite **Konsole** sein.

| Dialog | Ursache | Lösung im Dialog |
| --- | --- | --- |
| **Minecraft® EULA akzeptieren** | Die Lizenzbedingungen von Minecraft sind noch nicht akzeptiert. | **Akzeptieren** |
| **Nicht unterstützte Java-Version** | Der Server braucht eine andere Java-Version. | **Docker Image aktualisieren** |
| **Nicht genügend Arbeitsspeicher** | Der Server braucht mehr Arbeitsspeicher (RAM), als er hat. | keine, nur Hinweis |
| **Nicht genügend Speicherplatz** | Bei Spielen, die über Steam installiert werden, fehlt für eine Installation oder ein Update freier Speicherplatz. | keine, nur Hinweis |

> [!NOTE]
> Fehlt Dir im Team das passende Recht für die Lösung, zeigt der Dialog statt des Buttons: „Das kann nur jemand mit den passenden Rechten im Team erledigen. Sag dem Inhaber oder einem Admin Bescheid.“

## Minecraft EULA akzeptieren

Ein Minecraft-Server startet erst, wenn die EULA akzeptiert ist. Die EULA (End User License Agreement) sind die Lizenzbedingungen von Mojang für Minecraft.

1. **Bedingungen lesen**\
   Im Dialog **Minecraft® EULA akzeptieren** führt Dich der Link **Minecraft® EULA** zu den Bedingungen.

2. **Akzeptieren**\
   Klicke auf **Akzeptieren**. Die Verwaltung trägt `eula=true` in die Datei `eula.txt` ein und startet Deinen Server neu. Du siehst die Meldung „EULA akzeptiert“.

   ![Dialog „Minecraft® EULA akzeptieren“ mit dem Link „Minecraft® EULA“ und dem markierten Button „Akzeptieren“](images/01-eula-akzeptieren.webp)

Dafür brauchst Du im Team die Rechte **Datei-Browser** und **Starten & Stoppen**. Wie Du die EULA von Hand akzeptierst, steht unter [Minecraft EULA akzeptieren](/tutorials/gameserver/minecraft/accept-minecraft-eula).

## Java-Version wechseln

Server, die auf Java laufen, wie Minecraft Java Edition, brauchen je nach Version und Server-Software eine bestimmte Java-Version. Passt sie nicht, startet der Server nicht.

1. **Java-Version wählen**\
   Wähle im Dialog **Nicht unterstützte Java-Version** unter **Java-Version auswählen** eine Version aus. Die Verwaltung schlägt Dir bereits eine passende Version vor.

   ![Dialog „Nicht unterstützte Java-Version“ mit der vorgeschlagenen Version „Java 21“ unter „Java-Version auswählen“ (1) und dem Button „Docker Image aktualisieren“ (2)](images/02-java-version-waehlen.webp)

2. **Übernehmen**\
   Klicke auf **Docker Image aktualisieren**. Die Java-Version wird umgestellt und Dein Server startet neu.

Dafür brauchst Du im Team die Rechte **Version ändern** und **Starten & Stoppen**. Die Java-Version kannst Du bei Minecraft auch jederzeit selbst im **Config-Editor** einstellen, siehe [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

## Zu wenig Arbeitsspeicher

Der Dialog **Nicht genügend Arbeitsspeicher** erscheint, wenn Dein Server mehr Arbeitsspeicher (RAM) braucht, als ihm zugewiesen ist. Bis Du etwas änderst, schlägt jeder Start fehl. Du hast zwei Möglichkeiten:

- **Mehr Arbeitsspeicher buchen:** Erhöhe den RAM über **Ressourcen ändern**, siehe [Ressourcen ändern](/tutorials/gameserver/change-resources).
- **Bedarf senken:** Entferne Plugins oder Mods, die Du nicht brauchst.

Wie viel Arbeitsspeicher Dein Server in letzter Zeit genutzt hat, siehst Du unter [Metriken ansehen](/tutorials/gameserver/view-metrics).

## Zu wenig Speicherplatz

Der Dialog **Nicht genügend Speicherplatz** erscheint, wenn bei einem Spiel, das über Steam installiert wird, eine Installation oder ein Update nicht abgeschlossen werden kann, weil der Speicherplatz Deines Servers voll ist.

1. **Platz schaffen**\
   Lösche im **Datei-Browser** Dateien, die Du nicht mehr brauchst, zum Beispiel alte Logs oder nicht mehr genutzte Welten. Siehe [Datei-Browser nutzen](/tutorials/gameserver/use-file-browser).

2. **Oder Speicherplatz erweitern**\
   Buche über **Ressourcen ändern** mehr Speicherplatz dazu, siehe [Ressourcen ändern](/tutorials/gameserver/change-resources).

3. **Erneut versuchen**\
   Starte die Installation oder das Update danach noch einmal.

> [!TIP]
> Läuft Dein Server, warnt Dich die **Übersicht** in der Box **Ressourcennutzung** schon vorher mit „Dein Speicherplatz ist fast voll“. Über **Speicherplatz erweitern** kommst Du direkt zur Erweiterung.

## Wenn Du den Server gar nicht starten kannst

Manchmal ist der Start-Button gesperrt oder die Aktion wird abgelehnt, ohne dass der Server selbst einen Fehler hat:

| Anzeige | Bedeutung | Was Du tun kannst |
| --- | --- | --- |
| Status **Wartung** | Am Hostsystem wird gerade gearbeitet, Aktionen sind kurzzeitig nicht verfügbar. | Warte, bis die Wartung vorbei ist. |
| „Auf Deinem Server läuft gerade ein Vorgang der Weltenverwaltung oder ein Speichern der Konfiguration.“ | Starten und Neustarten warten, bis der Vorgang fertig ist. Stoppen geht weiterhin. | Warte, bis der Vorgang fertig ist. |
| „Aktion fehlgeschlagen“ mit „Der Server ist gerade nicht erreichbar.“ | Der Server antwortet gerade nicht. | Versuche es in ein paar Minuten erneut. |
| **Server abgelaufen** | Die Laufzeit ist vorbei, die Konsole ist aus. Nach Ablauf der angezeigten Frist werden alle Daten endgültig gelöscht. | Verlängere den Server rechtzeitig, siehe [Gameserver verlängern](/tutorials/gameserver/renew-server). |
| **Deine Testzeit ist vorbei** | Dein Test-Server ist gestoppt. Nach Ablauf der angezeigten Frist wird er mit allen Dateien gelöscht. | Wandle ihn vorher in einen normalen Server um, siehe [Test-Server](/tutorials/general/billing/trial-server). |
| **Server gesperrt** | Dein Server wurde gesperrt. | Klicke auf **Ticket erstellen** und kläre es mit unserem Support. |

Ist der Start-Button ausgegraut, ohne dass eine dieser Anzeigen erscheint, fehlt Dir vielleicht im Team das Recht **Starten & Stoppen**.

## Wenn kein Dialog erscheint

Nicht jeder Fehler wird automatisch erkannt. Dann hilft ein Blick in die Ausgabe:

1. **Konsole öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Konsole**.

2. **Server starten**\
   Starte den Server und beobachte die Ausgabe in der **Live Konsole**.

3. **Fehlermeldung suchen**\
   Achte auf die letzten Zeilen, bevor der Server stoppt. Häufig stehen dort Wörter wie `Error`, `Exception` oder `failed`.

Wie Du die Konsole nutzt, erfährst Du unter [Konsole nutzen](/tutorials/gameserver/use-console). Für einige Spiele gibt es eigene Hilfen, zum Beispiel [Minecraft-Abstürze beheben](/tutorials/gameserver/minecraft/fix-server-crashes) oder [Probleme auf dem Arma Reforger Server beheben](/tutorials/gameserver/arma-reforger/troubleshoot-server). Hast Du gerade viel geändert, kann auch ein [Backup](/tutorials/gameserver/create-backup) oder eine [Neuinstallation](/tutorials/gameserver/reinstall-or-update-server) helfen.

Wenn Du nicht weiterkommst, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und kopiere die Fehlermeldung aus der Konsole hinein.
