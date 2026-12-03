---
slug: "setup-squaremap"
language: "en"
title: "How to Set Up squaremap on a Minecraft Java Edition Server"
description: "Set up squaremap on a Minecraft Java Edition server"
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
short_title: "Set Up squaremap"
sort: 4
related: ["gameserver/minecraft/addons/setup-pl3xmap", "gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/moderate-server"]
---

squaremap creates a minimalistic 2D web map of your Minecraft server. The map is rendered in vanilla style and can be opened directly in a browser.

> [!WARNING]
> squaremap requires its **own port** for the web server. Do **not** use your server's **Game port**!

> [!NOTE]
> This guide covers the plugin version of squaremap for **Paper** and **Purpur** servers. squaremap is also available as a mod for mod servers; this guide does not cover that version.

> [!NOTE]
> If you do not own the server, you need the team permissions **Plugins & Mods** and **View Network**. Without them the sidebar entries are greyed out.

## Step 1: Install the plugin

1. **Install plugin**\
   In your dashboard, click **Plugins & Mods** in the sidebar. On a plugin server the page is called **Plugins**. Enter `squaremap` in the **Search** field and click **Install** on the result. The **Install** window opens. Click **Install** there again to start the installation. To learn exactly how, see [Install Plugins](/tutorials/gameserver/minecraft/install-plugins).

   !["Plugins" page with the search term squaremap in the "Search" field (1), the source Modrinth is chosen, the "Install" button of the squaremap plugin (2)](images/01-squaremap-suchen.en.webp)

   Alternatively, download [squaremap](https://modrinth.com/plugin/squaremap) for your server version yourself and place the `.jar` file into the `plugins` folder.

2. **Restart server**\
   Restart your server so the config files are created.

## Step 2: Find a free port

1. **Open network section**\
   In your dashboard, click **Network** in the sidebar. There you will find an overview of all ports of your server.

2. **Choose a port**\
   Choose a port in the **Free-to-use ports** area and note it down. The tiles there are called **Additional port**. No firewall whitelisting is required.

   !["Network" page with the game port 169.254.169.254:25565 and three "Additional port" tiles under "Free-to-use ports", the tile 169.254.169.254:25570 is highlighted](images/02-freier-port.en.webp)

> [!WARNING]
> Do **not** use a port from the **Game ports** area! Your game uses these ports itself. squaremap requires a separate port.

> [!NOTE]
> If the **Free-to-use ports** area is missing, no additional ports are allocated to your server. To learn more about the ports, see [Understand Network and Ports](/tutorials/gameserver/understand-network-and-ports).

## Step 3: Configure the config file

1. **Open config file**\
   In your dashboard, click **File Manager** in the sidebar and open the file `plugins/squaremap/config.yml`. To learn how the file manager works, see [Use File Manager](/tutorials/gameserver/use-file-browser).

2. **Find port section**\
   Look for the `internal-webserver` section:

   ```yaml
   settings:
     internal-webserver:
       enabled: true
       bind: 0.0.0.0
       port: 8080
   ```

3. **Replace port**\
   Replace `8080` with your chosen port from Step 2.

4. **Save changes**\
   Save the file.

   !["Edit File" dialog with the squaremap config.yml, the line port: 25570 under internal-webserver (1) and the "Save" button (2) are highlighted](images/03-squaremap-config.en.webp)

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Open the map**\
   Clicking the port's tile on the **Network** page copies the address and port. Add `http://` in front of it in your browser:

   ```text
   http://YOUR_SERVER_ADDRESS:YOUR_PORT
   ```
