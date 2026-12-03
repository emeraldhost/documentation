---
slug: "setup-plasmo-voice"
language: "en"
title: "How to Set Up Plasmo Voice on a Minecraft Java Edition Server"
description: "Set up Plasmo Voice on a Minecraft Java Edition server"
tags: []
date: "2026-04-17"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Plasmo Voice"
sort: 5
related: ["gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-pl3xmap", "gameserver/minecraft/addons/setup-simple-voice-chat"]
---

Plasmo Voice brings proximity voice chat to your Minecraft server. It is similar to Simple Voice Chat, but offers additional features like groups and radios.

> [!NOTE]
> Plasmo Voice uses a UDP port for voice chat. We recommend a port from **Free-to-use ports** instead of the **Game port**.

> [!NOTE]
> All players who want to use the voice chat must also have the [Plasmo Voice Mod](https://modrinth.com/mod/plasmo-voice) installed.

## Step 1: Install the mod or plugin

1. **Download Plasmo Voice**\
   Download [Plasmo Voice](https://modrinth.com/plugin/plasmo-voice) for your server version.
   - For **Fabric/Forge/NeoForge**: Download the mod version and place it in the `mods` folder.
   - For **Paper/Folia**: Download the plugin version and place it in the `plugins` folder.

2. **Restart server**\
   Restart your server so the config files are created.

> [!TIP]
> Instead of uploading the file yourself, you can also search for and install Plasmo Voice in the dashboard on the **Plugins & Mods** page. You can find out how in [Install plugins](/tutorials/gameserver/minecraft/install-plugins) and [Install mods](/tutorials/gameserver/minecraft/install-mods).

## Step 2: Look up a free port

1. **Open network**\
   Open your server's dashboard and click **Network** in the left sidebar.

2. **Choose a free port**\
   The **Free-to-use ports** section lists the additional ports your server has for your own services such as Plasmo Voice, TCP or UDP. No firewall whitelisting is required. Choose one of these ports and note it down.

   !["Network" page with the sections "Game ports" and "Free-to-use ports", the tile with 169.254.169.254:25570 is highlighted](images/01-freier-port.en.webp)

> [!WARNING]
> Do **not** use the **Game port** or a port listed under **Game ports**. Your game uses these ports automatically.

> [!NOTE]
> To open the **Network** page, your team role needs the **View Network** permission. If the **Free-to-use ports** section is missing, your server has no free additional port. In that case keep `port = 0` in Step 3, and Plasmo Voice shares the **Game port**.

## Step 3: Adjust the config file

1. **Open config file**\
   Open your server's dashboard, click **File Manager** in the left sidebar and go to the Plasmo Voice config file.
   - **Fabric/Forge/NeoForge**: `config/plasmovoice/config.toml`
   - **Paper/Folia**: `plugins/PlasmoVoice/config.toml`

2. **Find port line**\
   Open the file and look for the line:

   ```text
   port = 0
   ```

3. **Replace port**\
   Replace `0` with your chosen port from Step 2.

   ```text
   port = YOUR_PORT
   ```

4. **Save changes**\
   Save the file.

   !["Edit File" dialog with the Plasmo Voice config.toml and the line port = 25570, the "Save" button is highlighted](images/02-plasmovoice-config.en.webp)

> [!TIP]
> The default value `0` means Plasmo Voice uses your server's **Game port**. To avoid conflicts we recommend using a dedicated port.

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Check console**\
   Check the server console to verify that Plasmo Voice started successfully.
