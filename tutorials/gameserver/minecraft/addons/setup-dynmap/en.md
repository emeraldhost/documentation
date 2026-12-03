---
slug: "setup-dynmap"
language: "en"
title: "How to Set Up Dynmap on a Minecraft Java Edition Server"
description: "Set up Dynmap on a Minecraft Java Edition server"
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
short_title: "Set Up Dynmap"
sort: 2
related: ["gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-pl3xmap"]
---

Dynmap creates an interactive web map of your Minecraft server that you can open in a browser, similar to Google Maps for your world.

> [!WARNING]
> Dynmap requires its **own port** for the web server. Do not use your server's **Game port** for it.

## Step 1: Install the plugin or mod

> [!TIP]
> If your server has the **Plugins & Mods** entry in the sidebar, you can search for Dynmap there and install it directly. You can find out how in [Install Plugins](/tutorials/gameserver/minecraft/install-plugins) and [Install Mods](/tutorials/gameserver/minecraft/install-mods). Restart your server afterwards and continue with Step 2.

Without this page, you install Dynmap manually:

1. **Download Dynmap**\
   Download Dynmap for your server version.
   - For **Fabric/Forge**: Download the mod version from [Modrinth](https://modrinth.com/plugin/dynmap) and place it in the `mods` folder.
   - For **Paper/Spigot/Bukkit**: Download the plugin version from [SpigotMC](https://www.spigotmc.org/resources/dynmap%C2%AE.274/) and place it in the `plugins` folder.

2. **Restart server**\
   Restart your server so the config files are created.

## Step 2: Choose a free port

1. **Open network section**\
   Open your server's dashboard and click **Network** in the left sidebar. There you see all ports allocated to your server.

2. **Choose a port**\
   In the **Free-to-use ports** section, choose a port and note it down. You can use these ports for your own services such as the Dynmap web server, TCP or UDP. No firewall whitelisting is required.

   !["Network" page with the "Game ports" and "Free-to-use ports" sections, the free port 169.254.169.254:25570 is highlighted](images/01-freier-port.en.webp)

> [!WARNING]
> Do not use any port from the **Game ports** section. Your game uses these ports itself. Dynmap needs a port of its own.

> [!NOTE]
> If the **Network** entry is greyed out, your team role lacks the **View Network** right. If the **Free-to-use ports** section is missing, no free-to-use ports are allocated to your server. In that case, contact us via a [support ticket](/tutorials/general/create-support-ticket).

## Step 3: Configure the config file

1. **Open config file**\
   Open the Dynmap config file in the **File Manager**.
   - **Fabric/Forge**: `dynmap/configuration.txt`
   - **Paper/Spigot/Bukkit**: `plugins/dynmap/configuration.txt`

2. **Find port line**\
   Open the file and look for the line:

   ```text
   webserver-port: 8123
   ```

3. **Replace port**\
   Replace `8123` with your chosen port from Step 2.

   ```text
   webserver-port: YOUR_PORT
   ```

4. **Save changes**\
   Save the file.

   !["Edit File" dialog with the Dynmap configuration.txt, the line "webserver-port: 25570" (1) and the "Save" button (2) are highlighted](images/02-configuration-txt.en.webp)

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Open the map**\
   Open the web map in your browser at:

   ```text
   http://YOUR_SERVER_IP:YOUR_PORT
   ```

> [!TIP]
> On first start, Dynmap renders the entire world. Depending on world size, this can take several hours. After that, only changes are re-rendered.
