---
slug: "setup-simple-voice-chat"
language: "en"
title: "How to Set Up Simple Voice Chat on a Minecraft Java Edition Server"
description: "Set up Simple Voice Chat on a Minecraft Java Edition server"
tags: []
date: "2026-01-02"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Simple Voice Chat"
sort: 6
related: ["gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-pl3xmap", "gameserver/minecraft/addons/setup-squaremap", "gameserver/minecraft/change-gamemode"]
---

Simple Voice Chat enables proximity voice chat on your Minecraft server: players can talk to each other based on how close they are in-game.

> [!WARNING]
> Simple Voice Chat requires its **own port**. Do **not** use the **Game port** of your server.

> [!NOTE]
> All players who want to use the voice chat must also have the [Simple Voice Chat Mod](https://modrinth.com/plugin/simple-voice-chat) installed.

> [!IMPORTANT]
> Vanilla runs neither plugins nor mods. Switch your server to Paper (plugin) or Fabric (mod) first, see [Change Version](/tutorials/gameserver/minecraft/change-version).

## Step 1: Install the mod or plugin

1. **Download the mod or plugin**\
   Download [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) for your server version.
   - For **Fabric/Forge**: Download the mod version and place it in the `mods` folder.
   - For **Paper/Spigot/Bukkit**: Download the plugin version and place it in the `plugins` folder.

   If the sidebar of your dashboard shows **Plugins & Mods**, you can also search for Simple Voice Chat there, click **Install**, choose the matching version and confirm with **Install** in the dialog.

   !["Plugins" page with the search for Simple Voice Chat (1) and the "Install" button of the result (2)](images/01-voice-chat-suchen.en.webp)

2. **Restart server**\
   Restart your server so the config files are created.

## Step 2: Choose a free port

1. **Open network section**\
   Open your server's dashboard and click **Network** in the sidebar. There you will find an overview of all ports of your server.

2. **Choose a port**\
   Choose a port under **Free-to-use ports** and note it down. You can use these ports for TCP and UDP. No firewall whitelisting is required.

   !["Network" page, "Free-to-use ports" section with two additional ports, the port 169.254.169.254:25570 is highlighted](images/02-freier-port.en.webp)

> [!WARNING]
> Do **not** use the **Game port** or one of the **Game ports** of your server. Your game uses these ports itself. Simple Voice Chat needs a separate port.

## Step 3: Adjust the config file

1. **Open config file**\
   Navigate to the Simple Voice Chat config file in the **File Manager**.
   - **Fabric/Forge**: `config/voicechat/voicechat-server.properties`
   - **Paper/Spigot/Bukkit**: `plugins/voicechat/voicechat-server.properties`

2. **Find port line**\
   Open the file and look for the line:

   ```text
   port=24454
   ```

3. **Replace port**\
   Replace `24454` with your chosen port from Step 2.

   ```text
   port=YOUR_PORT
   ```

4. **Save changes**\
   Save the file.

   ![voicechat-server.properties in the "Edit File" dialog with the line port=25570, the caret in that line, the "Save" button is highlighted](images/03-voicechat-config.en.webp)

> [!TIP]
> You can leave the other settings like `bind_address` or `voice_host` at their default values. They work for most servers.

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Check console**\
   Check your server's **Console** to verify that Simple Voice Chat started without an error message.
