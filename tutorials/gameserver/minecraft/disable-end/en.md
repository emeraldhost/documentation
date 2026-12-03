---
slug: "disable-end"
language: "en"
title: "How to Disable the End on a Minecraft Java Edition Server"
description: "Disable the End on a Minecraft Java Edition server"
tags: []
date: "2026-05-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Disable End"
sort: 14
related: ["gameserver/minecraft/create-backup", "gameserver/minecraft/delete-world", "gameserver/minecraft/disable-nether", "gameserver/minecraft/disable-locator-bar"]
---

When the End is disabled, end portals stop working and players can no longer enter the End dimension. Players who are already in the End are moved back to the overworld on their next login.

> [!WARNING]
> This setting is only available on **Bukkit-based servers** (Paper, Spigot, Purpur, Folia), because it lives in the file `bukkit.yml`. On **Vanilla, Forge, Fabric and NeoForge**, the End cannot be disabled via a server setting, those platforms require a datapack or mod.

## Disable the End in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Switch to expert mode**\
   Click **Expert mode** at the top right. This setting is not shown in **Simple mode**.

3. **Find the setting**\
   Under **Settings** on the left, click **World**, or search for `allow-end` in the **Search name or key** field. The setting is called **The End reachable**.

4. **Turn the setting off**\
   Turn **The End reachable** off.

   ![Config editor in expert mode, search "allow-end": the "The End reachable" switch, turned off, is highlighted](images/01-ende-erreichbar.en.webp)

5. **Save**\
   Click **Review and save**. If your server is running, choose **Restart** in the dialog, because the change only takes effect after a restart. With **No restart**, the End stays reachable until the next restart. You can find all options in the [Config Editor](/tutorials/gameserver/use-config-editor) guide.

If you cannot find the setting, your server has no `bukkit.yml`. That is the case on Vanilla, Forge, Fabric and NeoForge, or if your server has never been started.

## Disable the End manually in bukkit.yml

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Open bukkit.yml**\
   Click **File Manager** in the left sidebar and double-click the file `bukkit.yml`. The **Edit File** dialog opens. Alternatively, connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file there.

3. **Find the entry**\
   Inside the `settings` section, look for the following entry:

   ```yaml
   allow-end: true
   ```

4. **Change the value**\
   Change the value to `false`:

   ```yaml
   allow-end: false
   ```

   !["Edit File" dialog with bukkit.yml, the second line reads "allow-end: false", the "Save" button is highlighted](images/02-bukkit-yml.en.webp)

5. **Start the server**\
   Save the file and start your server.

You can learn more about editing files in the [File Manager](/tutorials/gameserver/use-file-browser) guide.

> [!TIP]
> To re-enable the End, turn **The End reachable** back on, or set the value back to `true` and restart the server. Existing End worlds (`world_the_end`) are preserved.
