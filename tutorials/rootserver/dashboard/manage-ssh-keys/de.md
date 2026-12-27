---
slug: "ssh-schluessel-hinterlegen"
language: "de"
title: "So hinterlegst Du SSH-Schlüssel für Deine Rootserver"
description: "SSH-Schlüssel in Deinem Konto hinterlegen, im Team teilen und bei der Bestellung eines Rootservers automatisch mitgeben"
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
short_title: "SSH-Schlüssel hinterlegen"
sort: 4
related: ["rootserver/basic-configuration/secure-ssh-access", "rootserver/linux/connect-to-linux-server", "rootserver/dashboard/reinstall-operating-system", "general/teams/manage-roles-and-permissions"]
---

Mit einem SSH-Schlüssel meldest Du Dich ohne Passwort an Deinem Linux-Rootserver an. Ein SSH-Schlüssel besteht aus zwei Teilen: dem privaten Schlüssel, der auf Deinem Rechner bleibt, und dem öffentlichen Schlüssel, den Du auf dem Server hinterlegst. Unter **SSH-Schlüssel** in Deinem Konto speicherst Du öffentliche Schlüssel einmal und wählst sie bei jeder Bestellung eines Rootservers aus.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:29](https://www.youtube.com/watch?v=_H234hyZNR0&t=149s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

> [!CAUTION]
> Füge im Dashboard nur Deinen öffentlichen Schlüssel ein, also den Inhalt der Datei mit der Endung `.pub`. Gib Deinen privaten Schlüssel niemals weiter.

## Schlüsselpaar erstellen

Hast Du noch kein Schlüsselpaar, erstellst Du es auf Deinem Rechner, z.B. unter Windows in der PowerShell oder unter Linux und macOS im Terminal:

```bash
ssh-keygen -t ed25519
```

Der öffentliche Schlüssel liegt danach in der Datei `id_ed25519.pub` im Ordner `.ssh` Deines Benutzerverzeichnisses. Mehr dazu unter [SSH-Zugang absichern](/tutorials/rootserver/basic-configuration/secure-ssh-access).

## SSH-Schlüssel hinzufügen

1. **Seite öffnen**\
   Öffne über Dein Benutzermenü in der Navigationsleiste **Konto**. Klicke in der Seitenleiste unter **Ressourcen** auf **SSH-Schlüssel**.

2. **Dialog öffnen**\
   Klicke auf **Schlüssel hinzufügen**. Es öffnet sich der Dialog **SSH-Schlüssel hinzufügen**.

   ![Seite „SSH-Schlüssel“ mit einem hinterlegten Schlüssel „Laptop“ und markiertem Button „Schlüssel hinzufügen“](images/01-schluessel-hinzufuegen.webp)

3. **Öffentlichen Schlüssel einfügen**\
   Kopiere den kompletten Inhalt Deiner `.pub`-Datei in das Feld **Öffentlicher Schlüssel**. Er besteht aus einer Zeile, z.B. `ssh-ed25519 AAAA... dein-kommentar`.

4. **Namen vergeben**\
   Trag im Feld **Name** einen Namen ein, an dem Du den Schlüssel wiedererkennst, z.B. den Namen Deines Laptops. Das Feld ist optional. Lässt Du es leer, wird der Kommentar am Ende des Schlüssels übernommen.

5. **Sichtbarkeit wählen**\
   Wähle unter **Sichtbarkeit** zwischen **Persönlich** (nur Du siehst den Schlüssel) und **Team** (siehe unten).

6. **Automatisch anwenden**\
   Aktiviere **Automatisch anwenden**, wenn der Schlüssel bei Deinen Bestellungen neuer Rootserver automatisch ausgewählt werden soll.

   ![Dialog „SSH-Schlüssel hinzufügen“ mit eingefügtem öffentlichen Schlüssel (1), dem Namen „Laptop Büro“, der Auswahl „Sichtbarkeit“ mit „Persönlich“ und „Team“ (2) und „Automatisch anwenden“ (3)](images/02-ssh-schluessel-einfuegen.webp)

7. **Speichern**\
   Klicke auf **Hinzufügen**. Der Schlüssel erscheint in der Tabelle mit **Name**, **Fingerprint** und **Algorithmus**. Der Fingerprint ist eine kurze Prüfsumme, an der Du den Schlüssel eindeutig erkennst.

Über jeden hinzugefügten und gelöschten Schlüssel benachrichtigen wir Dich per E-Mail und in der Glocke im Dashboard. So bemerkst Du sofort, wenn jemand anderes einen Schlüssel zu Deinem Konto hinzufügt oder daraus löscht.

### Unterstützte Schlüsseltypen

| Typ | Beginnt mit |
| --- | --- |
| Ed25519 (empfohlen) | `ssh-ed25519` |
| RSA | `ssh-rsa` |
| ECDSA | `ecdsa-sha2-` |
| DSA (veraltet) | `ssh-dss` |

Erscheint die Meldung „Das ist kein gültiger öffentlicher SSH-Schlüssel“ oder „Der SSH-Schlüssel enthält ungültige Zeichen“, kopiere den Schlüssel erneut komplett und ohne Zeilenumbrüche.

## Schlüssel im Team teilen

Ein SSH-Schlüssel gehört immer Dir persönlich. Mit der Sichtbarkeit **Team** machst Du ihn für andere sichtbar: Er wird für die Mitglieder aller Teams sichtbar, in denen Du Inhaber bist oder das Recht **SSH-Schlüssel fürs Team** hast.

![Seite „SSH-Schlüssel“ mit dem eigenen Schlüssel „Laptop“, dessen Schalter „Team“ eingeschaltet ist (1), und dem Abschnitt „Team-Schlüssel“ mit dem Schlüssel „Deploy Luca“ und seinem Besitzer luca (2)](images/03-schluessel-im-team-teilen.webp)

- Um einen bestehenden Schlüssel zu teilen, schalte in seiner Zeile den Schalter **Team** ein. Ausschalten macht ihn wieder persönlich.
- Schlüssel, die andere mit Dir teilen, siehst Du im Abschnitt **Team-Schlüssel** mit ihrem **Besitzer**. Du kannst sie bei einer Bestellung auswählen, aber nicht bearbeiten oder löschen.
- Bearbeiten und Löschen kann ein Schlüssel immer nur sein Besitzer.

## So kommen Schlüssel auf einen Server

1. **Bei der Bestellung auswählen**\
   Bestellst Du einen Rootserver, während Du angemeldet bist, gibt es im Bestellformular den Schritt **SSH-Schlüssel**. Dort wählst Du bis zu 20 Schlüssel aus. Deine eigenen Schlüssel mit **Automatisch anwenden** sind schon ausgewählt. Über **Neuen SSH-Schlüssel erstellen** fügst Du direkt dort einen neuen hinzu. Wie die Bestellung abläuft, steht unter [Server bestellen](/tutorials/general/billing/order-a-server).

2. **Bei der Einrichtung**\
   Bei Linux-Systemen werden die ausgewählten Schlüssel bei der Einrichtung für den Benutzer `root` hinterlegt. Du meldest Dich dann mit Deinem privaten Schlüssel an, siehe [Mit Deinem Linux Server verbinden](/tutorials/rootserver/linux/connect-to-linux-server).

3. **Bei einer Neuinstallation**\
   Installierst Du den Server neu, werden die bei der Bestellung gewählten Schlüssel erneut hinterlegt. Schlüssel von Personen, die nicht mehr zu Deinem Team gehören, werden dabei nicht mehr übernommen.

> [!IMPORTANT]
> Schlüssel werden nur bei der Bestellung einem Server zugeordnet. Einen Schlüssel, den Du später in Deinem Konto hinzufügst, bekommt ein bestehender Server nicht automatisch. Trage ihn dort selbst in die Datei `~/.ssh/authorized_keys` ein, wie in [SSH-Zugang absichern](/tutorials/rootserver/basic-configuration/secure-ssh-access) beschrieben. Auf Windows-Servern werden SSH-Schlüssel nicht automatisch hinterlegt.

## Schlüssel bearbeiten oder löschen

1. **Menü öffnen**\
   Klicke in der Zeile Deines Schlüssels rechts auf das Menü.

2. **Bearbeiten**\
   Wähle **Bearbeiten**, um im Dialog **SSH-Schlüssel bearbeiten** den **Name**, die **Sichtbarkeit** oder **Automatisch anwenden** zu ändern. Bestätige mit **Speichern**. Den Schlüssel selbst kannst Du nicht ändern. Für einen anderen Schlüssel löschst Du den alten und fügst den neuen hinzu.

3. **Löschen**\
   Wähle **Löschen** und bestätige im Dialog **SSH-Schlüssel löschen** mit **Löschen**. Das kann nicht rückgängig gemacht werden. Der Schlüssel wird dabei auch von allen Servern gelöst, denen er zugeordnet war.

> [!WARNING]
> Auf einem Server, der bereits läuft, kann der gelöschte Schlüssel weiterhin in der Datei `~/.ssh/authorized_keys` stehen. Prüfe das und entferne ihn dort selbst, wenn er keinen Zugriff mehr haben soll, z.B. nachdem ein Laptop verloren gegangen ist.

> [!TIP]
> Wenn Du Dich nach einer Änderung an der SSH-Konfiguration nicht mehr anmelden kannst, kommst Du über die [VNC-Konsole](/tutorials/rootserver/dashboard/use-vnc-console) trotzdem auf Deinen Server. Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
