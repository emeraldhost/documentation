---
slug: "change-motd"
language: "en"
title: "How to Change the MOTD on Your Minecraft Java Edition Server"
description: "Change the server message (MOTD) of your Minecraft server in the Config Editor, with colors, formatting and a preview"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change MOTD"
sort: 23
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-server-icon", "gameserver/minecraft/increase-slots", "gameserver/use-file-browser"]
---

The **MOTD** (message of the day) is the server message players see below your server's name in their server list. In the **Config Editor** you change it right in your server's dashboard, with colors, formatting and a preview of how your server looks in the server list.

> [!NOTE]
> If you are not the owner of the team, your role needs the **Config Editor** permission, otherwise you do not see the entry in the sidebar.

## Change the MOTD in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   Under **Settings** on the left, click **General**. There you find the setting **Server message (MOTD)**. It is also available in **Simple mode**.

3. **Enter your text**\
   Type your message into the input fields. You have two lines, each in its own field. A total of 256 characters is allowed, color and format codes included.

4. **Add colors and formatting**\
   First click into the line you want to style. Under **Insert into line 1** or **Insert into line 2** you find 16 color swatches and the buttons **Bold**, **Italic**, **Underline**, **Strikethrough** and **Reset**. A click inserts the matching code at the cursor position, for example `§c` for red. When you hover over a color swatch, you see the name and code of the color. **Reset** (`§r`) clears color and format for the rest of the line.

5. **Check the preview**\
   Next to the input fields, or below them on narrow screens, under **Preview in the server list**, you see how your server appears in the server list: with server icon, player count and your message. Every player sets the name in the first line themselves, it is not part of the MOTD.

   ![Config editor, "Server message (MOTD)" field: the two lines with §aWelcome to emerald.game and §7Survival with friends with the color swatches and formats under "Insert into line 2" (1) and the "Preview in the server list" (2)](images/01-motd.en.webp)

6. **Review and save**\
   The **Unsaved changes** bar appears at the bottom. Click **Review and save**. If your server is stopped, the change is saved right away and applies on the next start.

7. **Choose how to save**\
   If your server is running, the **Save changes** dialog opens. Under **When saving**, choose:

   | Option | What happens |
   | ------ | ------------ |
   | **Restart** | The server is stopped, the change is saved and the server starts again right away. This is the default. |
   | **Keep stopped** | The server is stopped and the change is saved. It stays off until you start it. |

   Then click **Stop, save and start** or **Stop and save**.

   !["Save changes" dialog with the change to "Server message (MOTD)", under "When saving" "Restart" is chosen and "No restart" is locked (1), the "Stop, save and start" button (2)](images/02-aenderungen-speichern.en.webp)

> [!NOTE]
> The MOTD is stored in the file `server.properties`, which your server overwrites when it stops. That is why the **No restart** option is locked for this change: the server has to be stopped to save. All players are disconnected in the process.

## Change the MOTD directly in the file

You can also change the MOTD directly in the file `server.properties`, for example in the [File Manager](/tutorials/gameserver/use-file-browser) or via [SFTP](/tutorials/gameserver/establish-sftp-connection).

1. **Stop the server**\
   Click **Stop** on the right of the header and confirm. Wait until your server is **Offline**.

2. **Open the file**\
   Open the file `server.properties` in the top folder of your server.

3. **Change the entry**\
   Find the line that starts with `motd=` and change the text after it:

   ```properties
   motd=Welcome to our Minecraft server!
   ```

   !["Edit File" dialog with the file server.properties, the line motd=Welcome to our Minecraft server! (1) and the "Save" button (2) are highlighted](images/03-server-properties-motd.en.webp)

4. **Save and start**\
   Save the file and click **Start** in the header.

> [!WARNING]
> Only edit `server.properties` while your server is stopped. If you change the file while the server is running, it overwrites the file when it stops and your change is lost.

> [!TIP]
> Colors, formatting and the second line are easiest to set up in the Config Editor, where you see the result right away in the preview. You find more about all settings in [Use Config Editor](/tutorials/gameserver/use-config-editor). If something does not work, open a support ticket in the dashboard.
