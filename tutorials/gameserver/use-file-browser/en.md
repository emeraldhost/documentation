---
slug: "use-file-browser"
language: "en"
title: "How to Use the File Manager of Your Game Server"
description: "Create, upload, edit and manage your game server's files and folders directly in the dashboard"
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
short_title: "Use File Manager"
sort: 5
related: ["gameserver/establish-sftp-connection", "gameserver/use-config-editor", "gameserver/create-backup", "gameserver/use-instances"]
---

With the **File Manager** you manage your server's files directly in the dashboard, no extra program needed. You can create, upload, edit, copy, move, rename, compress, decompress and delete files and folders.

> [!NOTE]
> To use the File Manager, you need the **File Browser** permission in your team. It lets you view, upload, edit and delete all files of your server, including all settings files. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Open the File Manager

Open your server's dashboard and click **File Manager** in the left sidebar. Click a folder to expand it. The path bar above the list shows which folder you are currently in. The house icon at the start of the path bar takes you back to the top folder of your server.

## SFTP credentials

At the very top of the **File Manager** you find four cards with your SFTP credentials: **FTP Server**, **FTP Port**, **FTP Username** and **FTP Password**. SFTP is an encrypted way to access your server files with a program such as FileZilla. On a smartphone, the cards are collapsed behind **FTP credentials**.

Click the eye icon to show the password. Click a value to copy it. How to connect with these credentials and how to generate a new password is explained in [Establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

> [!WARNING]
> The SFTP password applies to all game servers in your team. If you create a new password via **Generate a new FTP password**, the current one stops working immediately for all game servers in the team.

## Create files and folders

1. **Choose a folder**\
   In the **File Manager**, navigate to the folder where you want to create something.

2. **Create a file or folder**\
   Click **New File** or **New Folder** at the top. Alternatively, open the menu (**⋮**) of a folder and select **New File** or **New Folder** there.

   ![File browser of a Minecraft server with the "New File", "New Folder" and "Upload Files" buttons (1) and the path bar with the house icon (2) above the file list](images/01-datei-browser-werkzeugleiste.en.webp)

3. **Enter a name**\
   For a file, enter the name including its extension, e.g. `config.json`. For folder names, it's best to use only letters, numbers, dashes and underscores.

## Upload files

1. **Open the target folder**\
   In the **File Manager**, navigate to the folder the files should go into.

2. **Upload files**\
   Click **Upload Files** and select the files on your computer. You can also drag files from your computer's file explorer onto the list. The hint "Drop files here" then appears together with the target folder.

3. **Check the progress**\
   At the top of the header you see how many uploads are running and how far along they are. Click it to open the **Upload Progress** window with the details.

Use the menu (**⋮**) of a folder and **Upload to Folder** to upload files straight into that folder without opening it first.

> [!IMPORTANT]
> There is an upload limit for single files. If a file is larger, it is not uploaded and you see the message "File larger than the upload limit of …" with the exact limit. Upload such files via an [SFTP connection](/tutorials/gameserver/establish-sftp-connection).

> [!TIP]
> For many files at once, e.g. a complete world or a modpack, an SFTP connection is usually more reliable and faster as well.

## Edit files

1. **Open the file**\
   Double-click a text file or select **Edit** in the file's menu (**⋮**). The **Edit File** dialog opens with a code editor.

2. **Save your changes**\
   Click **Save** or press `Ctrl+S`.

   !["Edit File" dialog with server.properties open in the code editor and the "Save" button highlighted](images/02-datei-bearbeiten.en.webp)

Files that cannot be opened in the editor, e.g. archives or images, are downloaded when you double-click them.

> [!TIP]
> Many of your server's settings are easier to change in the [Config Editor](/tutorials/gameserver/use-config-editor) than by editing the configuration files by hand.

## Navigation and search

- **Search:** Use **Search files** to quickly find files and folders. Only folders that are already loaded are searched. Expand more folders to find additional files.
- **Sort:** Click the **Name**, **Size** or **Last modified** column to sort the list by it. Click again to reverse the order. On a smartphone, the **Last modified** column is hidden.
- **Select all:** **Select All** selects all entries in the current folder. Next to it you see how many folders and files it contains, e.g. "9 folders • 12 files". In a subfolder, the option is called "Select all in …" with the path of the folder.
- **Changes via SFTP:** If you changed files via SFTP, reload the page so the File Manager shows the changes.

## Actions in the file menu

The menu (**⋮**) at the end of a row gives you these actions. You can also open it by right-clicking the row.

| Action | Description |
| ------ | ----------- |
| **Edit** | Opens a text file in the editor. |
| **Download** | Downloads the file to your computer. |
| **Copy** | Creates a copy of the file. |
| **Move** | Moves the file or folder to a destination path you enter. |
| **Rename** | Gives the file or folder a new name. Shortcut: `F2`. |
| **Copy path** | Copies the path to the clipboard. |
| **Permissions** | Changes the access permissions of the file or folder. |
| **Compress** | Packs the file into an archive. |
| **Decompress** | Extracts an archive, e.g. a `.zip` or `.tar.gz` file, into the folder it is in. |
| **Delete** | Deletes the file or folder. Shortcut: `Del`. |

For folders, the menu also offers **Upload to Folder**, **New File** and **New Folder**. **Edit**, **Download**, **Copy** and **Compress** are only available for files, **Decompress** only for archives.

![Open menu (⋮) of the file server.properties with the actions from "Edit" to "Delete" highlighted](images/03-datei-menue.en.webp)

> [!WARNING]
> When you **Decompress** an archive, files with the same name in the target folder can be overwritten. Deleted files cannot be restored: "This action cannot be undone." It's best to create a [backup](/tutorials/gameserver/create-backup) before deleting files or making bigger changes.

## Change permissions

Permissions define who may read, write or execute a file. Usually you don't need to change them. Some programs or start scripts, however, need the permission to execute, for example.

1. **Open the dialog**\
   Open the menu (**⋮**) of the file or folder and select **Permissions**. The **Change Permissions** dialog opens.

2. **Enter a value**\
   Enter a three-digit value in the **Permissions** field, e.g. `644` for normal files or `755` for folders and executable files.

3. **Apply it**\
   Click **Change**.

## Work with several items at once

1. **Select items**\
   Tick the checkbox in front of the files and folders you want to work with. Hold `Shift` to select several entries at once.

2. **Choose an action**\
   A bar with the number of selected items appears at the bottom of the page. It offers these actions:

   - **Download:** appears as soon as you have selected at least one file and downloads all selected files one by one. Folders are skipped.
   - **Move:** moves all selected items to a destination path that you enter in the **Move Items** dialog.
   - **Archive:** packs all selected items into one archive.
   - **Delete:** deletes all selected items after a confirmation.

   ![File browser with three selected folders world, world_nether and world_the_end (1) and the bar at the bottom with "3 items selected" and the actions "Move", "Archive", "Delete" and "Cancel" (2)](images/04-mehrere-markieren.en.webp)

3. **Clear the selection**\
   Click **Cancel** or press `Esc` to clear the selection.

> [!TIP]
> To download a whole folder, select it, click **Archive** and then download the archive that was created.

## When the server is unreachable

If the File Manager shows "Server unreachable", there is currently no connection to your server. Your files are safe and will show up again as soon as the connection is back. Try again after a moment with **Try Again**. If the problem persists, [create a support ticket](/tutorials/general/create-support-ticket).
