---
slug: "create-privilege-key"
language: "en"
title: "How to Grant Admin Rights on Your TeamSpeak Server With a Token"
description: "Create a privilege key (token) for a server group, redeem it in the TeamSpeak client and delete tokens you no longer need"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Admin Rights With a Token"
sort: 2
related: ["teamspeak/overview-and-settings", "teamspeak/serverquery-login", "teamspeak/reinstall-server", "teamspeak/manage-bans"]
---

With a **token**, you give yourself or other users rights on your TeamSpeak server, e.g. admin rights. A token is a privilege key (TeamSpeak calls it "Privilege Key"): a long string that assigns a user to a specific server group when it is redeemed in the TeamSpeak client. This is how you get admin rights on your server after ordering it or after a reinstall.

## Prerequisites

- Your TeamSpeak server is running. The server groups and tokens are loaded live from your server.
- In your team, you have the **Privilege Keys (Tokens)** permission.

> [!CAUTION]
> Anyone who redeems a token for an admin group can manage your server afterwards. Only pass such tokens on to people you trust.

## Create a token

1. **Open the dashboard**\
   Open the dashboard of your TeamSpeak server.

2. **Open tokens**\
   In the left sidebar, click **Tokens**.

   ![Sidebar of the TeamSpeak server with the "Management" group and the "Tokens" entry highlighted (1)](images/02-tokens-oeffnen.en.webp)

3. **Create a new token**\
   Click **Create Token**. The **Create Token** dialog opens.

   !["Tokens" page with two tokens and the "Create Token" button highlighted (1)](images/03-token-erstellen-button.en.webp)

4. **Choose a server group**\
   Under **Server Group**, choose the group the user should get. For full admin rights, choose the "Server Admin" group. Only the regular server groups of your server are offered.

   !["Create Token" dialog with the "Server Group" field set to "Server Admin" highlighted (1) and the description "Admin für Luca" below](images/04-token-erstellen.en.webp)

5. **Enter a description**\
   Optionally, enter what or who the token is for under **Description**, e.g. "Admin für Luca". That way, you recognize it in the list later.

6. **Create the token**\
   Click **Create**. You receive the message "Your token has been created." and the token appears in the list.

> [!NOTE]
> If the message "The server groups could not be loaded right now. Please try again in a moment." appears, your server cannot be reached right now. Check in the **Overview** whether it is running and start it if needed.

## Copy a token

For each token, the list shows the **Description**, the **Token** itself and the **Group**.

1. **Show the token**\
   The token is hidden at first. In the **Token** column, click the eye icon (**Show password**) to make it visible.

   ![Token list with two tokens and the eye icon in the "Token" column highlighted (1)](images/05-token-anzeigen.en.webp)

2. **Copy the token**\
   Click the token. It is copied to your clipboard.

If you have many tokens, the **Search tokens...** field helps you.

## Redeem a token in the TeamSpeak client

1. **Connect to the server**\
   Connect to your server in the TeamSpeak client. You find the address in the **Overview** under **IP Address**.

2. **Redeem the token**\
   In the TeamSpeak client, use the function for redeeming a privilege key and paste the copied token there.

3. **Check your rights**\
   After redeeming, the user who redeemed the token belongs to the chosen server group. If you hover over that user in the server tree in the **Overview**, you see under **Groups** which groups they belong to.

   ![Part of the server tree with the user "Luca" in the channel Lobby and his tooltip with the "Groups" section with "Server Admin" highlighted (1)](images/06-gruppen-pruefen.en.webp)

> [!TIP]
> With admin rights, you can also create ServerQuery access in the TeamSpeak client. Learn how in [ServerQuery Login](/tutorials/teamspeak/serverquery-login).

## Delete a token

You should delete a token you no longer need or have passed on by mistake.

1. **Open the menu**\
   In the row of the token, click the menu (**…**) on the right and choose **Delete**.

2. **Confirm deletion**\
   The **Delete Token** dialog shows you once more which token you are deleting. Click **Delete**. You receive the message "The token has been deleted."

> [!IMPORTANT]
> A deleted token cannot be recovered. If you need it after all, create a new one.

## After a reinstall

A reinstall creates your server completely from scratch. All group assignments are lost in the process. Afterwards, create a new token for the "Server Admin" group and redeem it to get admin rights again. Learn more in [Reinstall your TeamSpeak server](/tutorials/teamspeak/reinstall-server).

> [!TIP]
> Learn how to lift bans on your server in [Lift bans](/tutorials/teamspeak/manage-bans). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
