---
slug: "establish-sftp-connection"
language: "en"
title: "How to Establish an SFTP Connection with Your Game Server"
description: "Connect to your game server via SFTP to edit, upload or delete files"
tags: []
date: "2025-06-24"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Establish SFTP Connection"
sort: 6
related: ["gameserver/use-file-browser", "gameserver/create-backup", "gameserver/create-database", "general/teams/manage-roles-and-permissions"]
---

With an **SFTP connection** you access all files of your game server through a program on your computer. SFTP is an encrypted file transfer and is especially useful for large files or many files at once, e.g. a complete world or a modpack.

> [!NOTE]
> You only see the credentials with the team permission **View SFTP Credentials**. If you don't have it, the hint "The SFTP credentials are not available for your role." appears in their place. Only members with the **Reset SFTP Password** permission may generate a new password. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Read the credentials and connect

1. **Open dashboard**\
   Open your dashboard and select your server.

2. **Open the File Manager**\
   In your server's dashboard, click **File Manager** in the left sidebar.

3. **Read the credentials**\
   At the very top you find four cards with your SFTP credentials: **FTP Server**, **FTP Port** (e.g. `2022`), **FTP Username** and **FTP Password**. On a smartphone, first tap **FTP credentials** to expand the cards. Click a value to copy it to the clipboard.

4. **Show the password**\
   The password is hidden. Click the eye icon in the **FTP Password** card to show it.

   ![The four cards "FTP Server" (sftp://game.emerald.game:2022), "FTP Port" (2022), "FTP Username" and "FTP Password"; the hidden password with the eye icon next to it in the "FTP Password" card is highlighted](images/01-sftp-zugangsdaten.en.webp)

5. **Open SFTP program**\
   Open an SFTP program of your choice, for example [FileZilla](https://filezilla-project.org/) or [WinSCP](https://winscp.net/index.php).

6. **Enter access data**\
   Choose SFTP as the protocol in the program and enter the credentials:

   - **Server:** The address from the **FTP Server** card.
   - **User name:** The value from the **FTP Username** card.
   - **Password:** The value from the **FTP Password** card.
   - **Port:** The value from the **FTP Port** card, e.g. `2022`.

   The **FTP Server** card shows the address in the form `sftp://game.emerald.game:2022`. If your program does not accept this form, enter only the host name without `sftp://` and without `:2022` as the server, in this example `game.emerald.game`.

7. **Manage files**\
   Now you can access your server's files, edit or delete them, or upload new files.

> [!IMPORTANT]
> Even though the cards say "FTP", the connection uses SFTP and not port `21`. If you use FTP or a different port, the login fails.

## Generate a new SFTP password

If you need a new password, e.g. because someone should no longer know the old credentials, you generate it directly in the **File Manager**.

> [!WARNING]
> There is one shared SFTP password for all game servers in your team. If you generate a new one, the current password stops working immediately for all game servers in the team. Everyone who accesses a server of the team via SFTP then has to update their saved credentials.

1. **Open the dialog**\
   Click the **Generate a new FTP password** icon at the top right of the **FTP Password** card. The **Generate new FTP password** dialog opens.

2. **Confirm**\
   Click **Generate new password**. After a moment, the message "Password regenerated successfully" appears.

   !["Generate new FTP password" dialog with the note that the previous password stops working for all gameservers in the team and the "Generate new password" button highlighted](images/02-ftp-passwort-neu-generieren.en.webp)

3. **Update your program**\
   Enter the new password in your SFTP program.

> [!TIP]
> For smaller changes you don't need an SFTP program: in the [File Manager](/tutorials/gameserver/use-file-browser) you can also edit and upload files directly in the dashboard.
