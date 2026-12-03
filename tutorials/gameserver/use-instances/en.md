---
slug: "use-instances"
language: "en"
title: "How to Use Instances on Your Game Server"
description: "Create multiple game instances on one game server, rename them and switch between them"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Use Instances"
sort: 20
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/change-resources", "gameserver/valheim/install-bepinex"]
---

With **Instances** you create multiple game instances on one server. This lets you switch between different worlds and savegames and rename or reinstall instances without losing any data.

You don't have to stick with the same game: when creating an instance, you can choose any game, e.g. an instance with Valheim or Valheim BepInEx on a Minecraft server.

## Instance slots

Open your server's dashboard and click **Instances** in the left sidebar. At the top of the **Game Instances** page you see how many instances you can still create, e.g. "only 1 instance left". If all slots are in use, you can add more via **Add instance slots**.

The table lists all instances with **Name**, **Product**, **Size**, **Status** (e.g. **Active** or **Archived**) and the date they were **Created**.

!["Game Instances" page with the free instance slots (1), the "Create Instance" button (2) and the table with the active instance "Pixelschmiede Survival" and the archived instance "Modpack Test", whose menu (…) is highlighted (3)](images/01-instanzen-tabelle.en.webp)

## Create an instance

1. **Open instances**\
   Open your server's dashboard and click **Instances** in the left sidebar.

2. **Create an instance**\
   Click **Create Instance**. The **New Instance** dialog opens.

3. **Select a game**\
   In the **Select Game** step, search for the game you want or narrow down the selection with the **All Platforms** filter. Select the game and click **Next**.

   !["New Instance" dialog, step "Select Game": the search for "Minecraft Java" with the "All Platforms" filter (1) and the "Minecraft Java Edition" card (2) are highlighted](images/02-spiel-auswaehlen.en.webp)

4. **Configure the instance**\
   In the **Configuration** step, enter a name for the instance. Then use the **Memory** and **Storage** sliders to set how many resources the instance gets. At the bottom you see whether this changes your **Monthly Price**. Then click **Next**.

   !["New Instance" dialog, step "Configuration": the instance name (1), the "Memory" slider at 4 GB (2) and at the bottom the "Monthly Price" with "No change" (3) highlighted](images/03-konfiguration.en.webp)

   > [!NOTE]
   > Which values you can set depends on the game.

5. **Payment**\
   If the new configuration costs more, the **Payment** step follows. There you pay the prorated amount for the remaining runtime. If it costs less, you get a credit instead. If the price stays the same, this step is skipped.

6. **Create it**\
   Check your selection in the **Review** step and click **Create**. The instance is then set up automatically, which can take a few minutes.

## Switch instances

On the **Game Instances** page, the **Status** column shows which instance is **Active**. You also see it in the **Overview** in the **Current Instance** box. You also get to the **Game Instances** page like this:

- Click the **Switch Instance** icon in your server's header, or
- open the **Actions** dropdown and select **Switch Instance**, or
- click **View All Instances** in the **Current Instance** box.

To switch to an archived instance:

1. **Start the switch**\
   On the **Game Instances** page, click the menu (**…**) in the row of the instance you want and select **Switch to**. Alternatively, click **Activate** next to another instance in the **Current Instance** box. The **Switch Instance** dialog opens.

   ![Open menu (…) of the archived instance "Modpack Test" with the "Switch to" entry highlighted](images/04-menue-wechseln-zu.en.webp)

2. **Review the switch**\
   In the **Confirmation** step you see your current instance under **Current Server** and next to it the **Target Instance**, each with its monthly price. Below that, **Instance Name** shows the name of the instance. At the bottom of the dialog you see whether you pay something (**To pay**), get a **Credit**, or whether it shows **No additional cost**. An extra charge is prorated for the remaining runtime.

   !["Switch Instance" dialog, step "Confirmation": on the left the current server with Minecraft Java Edition, on the right the "Target Instance" with product and monthly price (1), below it the instance name "Modpack Test", at the bottom the "No additional cost" note (2) highlighted](images/05-instanz-wechseln.en.webp)

3. **Pay**\
   If you have to pay, choose your payment method in the **Payment** step. Without an extra charge, this step is skipped.

4. **Complete the switch**\
   Click **Switch Instance**. You now see the progress, e.g. **Archiving Current Instance**, **Installing Target Instance** and **Restoring Instance Data**. Once the switch is complete, the page reloads.

> [!TIP]
> Create a backup before switching so you can fall back on an earlier state if needed. To learn how, see [Create Backup](/tutorials/gameserver/create-backup).

## Rename an instance

1. **Open the menu**\
   On the **Game Instances** page, click the menu (**…**) in the row of the instance.

2. **Rename**\
   Select **Rename**, enter the new name in the **Rename Instance** dialog and confirm with **Rename**.
