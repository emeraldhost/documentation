---
slug: "change-difficulty"
language: "en"
title: "How to Change the Difficulty on a Minecraft Java Edition Server"
description: "Change the difficulty on a Minecraft Java Edition server in the Config Editor or in server.properties"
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
short_title: "Change Difficulty"
sort: 25
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-spawn-protection", "gameserver/minecraft/change-simulation-distance", "gameserver/minecraft/change-view-distance"]
---

The difficulty determines how strong monsters are and whether hunger hurts. The quickest way to change it is the **Config Editor** in your server's dashboard, without opening the file `server.properties` yourself.

## The difficulty levels

| Choice in the Config Editor | Value in `server.properties` | Effect |
| --- | --- | --- |
| **Peaceful** | `peaceful` | Hostile monsters do not spawn, hunger does no damage |
| **Easy** | `easy` | Monsters deal little damage, hunger never lowers your health below 5 hearts |
| **Normal** | `normal` | Monsters deal more damage, hunger lowers your health down to half a heart |
| **Hard** | `hard` | Monsters deal the most damage, hunger can be lethal |

By default, the difficulty is set to **Easy** (`easy`).

> [!NOTE]
> If your world was created with **Hardcore** enabled (under **Gameplay**), it always plays on **Hard**, whatever difficulty you choose.

## Change the difficulty in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   Under **Settings** on the left, click **Gameplay**, or search for `Difficulty` in the search field. The setting **Difficulty** is shown in both views, **Simple mode** and **Expert mode**. In **Expert mode** you can also find it by its key `difficulty`.

3. **Choose the difficulty**\
   Under **Difficulty**, choose **Peaceful**, **Easy**, **Normal** or **Hard**. The **Unsaved changes** bar appears at the bottom.

   ![Config editor, search "Difficulty", "Gameplay" card: the "Difficulty" setting with the four options Peaceful, Easy, Normal and Hard and "Normal" picked is highlighted](images/01-schwierigkeit.en.webp)

4. **Review and save**\
   Click **Review and save**. If your server is stopped, the change is saved right away and applies on the next start.

5. **Choose how to save**\
   If your server is running, starting or stopping, the **Save changes** dialog opens. Under **When saving**, choose what happens to the server:

   | Option | What happens |
   | --- | --- |
   | **Restart** | The server is stopped, the change is saved and the server starts again right away. This option is preselected. |
   | **Keep stopped** | The server is stopped and the change is saved. It stays off until you start it. |
   | **No restart** | Not available here, because your server overwrites `server.properties` when it stops. |

6. **Confirm**\
   Click **Stop, save and start** or **Stop and save**. The Config Editor shows the progress until the change is saved.

   !["Save changes" dialog with the "Difficulty" change from Easy to Normal; the choice under "When saving" (1) and the "Stop, save and start" button (2) are highlighted](images/02-aenderungen-speichern.en.webp)

If your server has never been started, `server.properties` does not exist yet and the Config Editor cannot show the setting. In that case, click **Start server**. As soon as the file has been created, the Config Editor loads the settings automatically.

> [!NOTE]
> If you do not see **Config Editor** in the sidebar, your team role lacks the permission **Config Editor**.

## Change the difficulty manually in server.properties

> [!WARNING]
> Only edit `server.properties` while your server is stopped. The server overwrites the file when it stops, so changes made to the file while it runs are lost.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Open server.properties**\
   Click **File Manager** in the left sidebar and double-click the file `server.properties`. The **Edit File** dialog opens. Alternatively, connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file there.

3. **Find the entry**\
   Look for the following entry:

   ```properties
   difficulty=easy
   ```

4. **Change the value**\
   Replace the value with `peaceful`, `easy`, `normal` or `hard`, for example:

   ```properties
   difficulty=hard
   ```

   !["Edit File" dialog with the server.properties and the line difficulty=hard, the "Save" button is highlighted](images/03-server-properties-difficulty.en.webp)

5. **Start the server**\
   Save the file and start your server.

Minecraft rewrites and sorts `server.properties` on start. Your own comments in the file are lost.

> [!TIP]
> To learn how to change other settings and what the save options mean, see the [Config Editor](/tutorials/gameserver/use-config-editor) guide. If something does not work, open a support ticket in the dashboard.
