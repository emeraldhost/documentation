---
slug: "change-spawn-protection"
language: "en"
title: "How to Change the Spawn Protection on a Minecraft Java Edition Server"
description: "Set or turn off the spawn protection of a Minecraft Java Edition server in the Config Editor"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Spawn Protection"
sort: 27
related: ["gameserver/use-config-editor", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/change-world-border", "gameserver/minecraft/change-difficulty"]
---

The **spawn protection** defines the area around the spawn in which only OPs can build. You set it in the **Config Editor** of your Minecraft Java Edition server and turn it off with the value `0`.

> [!NOTE]
> If you are not the owner of the team, your role needs the **Config Editor** permission.

## Set the spawn protection

1. **Open the Config Editor**\
   Open your Minecraft server's dashboard and click **Config Editor** under **Management** in the left sidebar.

2. **Find the setting**\
   Click the **World** category under **Settings** on the left, or search for "Spawn protection" in the search field.

3. **Enter a value**\
   Enter the number of blocks you want for **Spawn protection**. Right below the name it says "Only OPs can build around the spawn. 0 turns the protection off.", below the input field the default "Default: 16".

   ![Config editor, search "Spawn protection", "World" card: the "Spawn protection" field with the value 32 is highlighted](images/01-spawnschutz.en.webp)

4. **Review and save**\
   As soon as you change a value, the **Unsaved changes** bar appears. Click **Review and save** there.

5. **Confirm saving**\
   If your server is stopped, the change is saved right away. The message "The new values apply on the next start." confirms it.

   If your server is running, the **Save changes** dialog opens. Under **When saving**, choose:

   - **Restart**: We stop the server, save and start it again right away. Confirm with **Stop, save and start**.
   - **Keep stopped**: We stop the server and save. It stays off until you start it. Confirm with **Stop and save**.

   You cannot choose **No restart** for the spawn protection, because the server overwrites the file with this setting when it stops.

   !["Save changes" dialog with the change to the spawn protection, "When saving" with the chosen option "Restart" (1) and the "Stop, save and start" button (2)](images/02-aenderungen-speichern.en.webp)

## Allowed values

| Value | Effect |
| ----- | ------ |
| `0` | Spawn protection off |
| `16` | Default value |
| `1` to `1000` | Radius of the protected square around the spawn in blocks |

> [!NOTE]
> The spawn protection only takes effect once at least one player is OP. As long as nobody has OP rights, all players can build at the spawn.

The Config Editor shows "0 to 64" as the range, and the buttons to increase and decrease the value stay within it. You can still enter values up to `1000`. If the value is above `64`, the hint "Outside 0 to 64. The value stays valid." points this out.

## Spawn protection in server.properties

The spawn protection is stored in the file `server.properties` under the key `spawn-protection`. In the Config Editor's **Expert mode** you see this key next to the name of the setting.

> [!IMPORTANT]
> If you prefer to edit `server.properties` yourself in the [File Manager](/tutorials/gameserver/use-file-browser) or via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first. The server overwrites the file when it stops, so a change made while it runs is lost. Minecraft also rewrites and sorts the file on start, so your own comments are lost.

> [!TIP]
> Anyone who should build at the spawn despite the spawn protection needs OP rights. You can find out how to grant them in [Grant OP rights](/tutorials/gameserver/minecraft/grant-op-rights). There is more about the Config Editor in [Use the Config Editor](/tutorials/gameserver/use-config-editor).

If something does not work, open a support ticket in the dashboard.
