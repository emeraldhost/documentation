---
slug: "increase-slots"
language: "en"
title: "How to Increase the Slots on a Minecraft Java Edition Server"
description: "Change the maximum number of players (max-players) of a Minecraft Java Edition server in the Config Editor or via SFTP"
tags: []
date: "2025-06-19"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Increase Slots"
sort: 22
related: ["gameserver/use-config-editor", "gameserver/change-resources", "gameserver/minecraft/improve-performance", "gameserver/establish-sftp-connection"]
---

The slots of your Minecraft server determine how many players may be online at the same time. In the dashboard, the setting is called **Maximum players** and you change it in the **Config Editor**, without editing a file by hand.

## Change the slots in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find maximum players**\
   On the left under **Settings**, click the **General** category. There you find the **Maximum players** setting. Alternatively, search for "players" in the search field at the top, or in **Expert mode** for the key `max-players`.

3. **Change the value**\
   Enter the number of players you want. The default is `20` ("Default: 20"), the range shown is 1 to 500. You can enter up to `1000`. A value above 500 is valid, the Config Editor then points this out with "Outside 1 to 500. The value stays valid." The **Unsaved changes** bar appears at the bottom.

   ![Config editor, search "Maximum players", "General" card: the "Maximum players" field with the value 40 is highlighted](images/01-maximale-spieler.en.webp)

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. With both options your server is stopped first, so every connected player is disconnected. **No restart** is not possible here, because the server overwrites `server.properties` when it stops.

   !["Save changes" dialog with the change to "Maximum players", "When saving" with the chosen option "Restart" (1) and the "Stop, save and start" button (2)](images/02-aenderungen-speichern.en.webp)

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more about modes, search and saving in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

If you are not the owner of the team, your role needs the **Config Editor** permission, otherwise you do not see the entry in the sidebar.

## Change the slots via SFTP

If you prefer to edit the file yourself, you can also do this via SFTP.

> [!WARNING]
> Stop your server before you edit `server.properties`. The server overwrites the file when it stops, so a change made while it is running gets lost.

1. **Stop the server**\
   In your server's dashboard, click **Stop** on the right of the header and confirm with **Stop** in the **Confirm Stop** dialog. Wait until the server is **Offline**. You can find more in [Overview and power](/tutorials/gameserver/server-overview-and-power).

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file `server.properties`.

3. **Change the entry**\
   Look for the `max-players` entry and change the value to the number of players you want, e.g.:

   ```properties
   max-players=20
   ```

4. **Start the server**\
   Save the file and click **Start** in the header.

## Plan enough memory

More players need more memory. If you raise the slots a lot, check whether your server's resources are still enough. You can book more memory via [Change resources](/tutorials/gameserver/change-resources).

> [!TIP]
> If something does not work, open a support ticket in the dashboard. You can find more tips for a smooth server in [Improve performance](/tutorials/gameserver/minecraft/improve-performance).
