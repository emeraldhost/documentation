---
slug: "switch-to-64-bit"
language: "en"
title: "How to Switch Your Garry's Mod Server to 64 Bit"
description: "Switch a Garry's Mod server from 32 bit to 64 bit in the Config Editor"
tags: []
date: "2026-12-27"
visibility: "public"
updated: "2026-12-27"
cta: "gameserver"
product_keys: ["garrys-mod"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Switch to 64 Bit"
sort: 17
related: ["gameserver/garrys-mod/configure-server", "gameserver/garrys-mod/create-backup", "gameserver/garrys-mod/install-darkrp", "gameserver/garrys-mod/change-tickrate"]
---
Your Garry's Mod server runs the 32-bit version by default. If you like, you can switch it to 64 bit in the **Config Editor**. The 64-bit version can use more memory, which helps e.g. on servers with many addons.

## Prerequisites

- You have a current backup of your server, see [Create a backup](/tutorials/gameserver/garrys-mod/create-backup).
- If you use your own modules in the `/garrysmod/lua/bin/` folder, e.g. MySQLOO, you need their 64-bit variant, see [Replace your own modules](#own-modules).

## Switch to 64 bit

1. **Open the Config Editor**\
   Open the dashboard of your server and click **Config Editor** in the left sidebar.

2. **Select 64 bit**\
   Under **Settings** on the left, click the **Server** category and choose **64 bit** for **Version (32 or 64 bit)**. Leave **Automatic updates** on so the server downloads the new version on its next start.

   ![Config Editor, "Server" card: "64 bit" is selected and highlighted (1) for the "Version (32 or 64 bit)" setting](images/01-64-bit-auswaehlen.en.webp)

3. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**. If your server is stopped, start it afterwards.

On startup, your server downloads the 64-bit version. This start therefore takes longer than usual.

<a name="own-modules"></a>

## Replace your own modules

Modules in the `/garrysmod/lua/bin/` folder must match the version of your server. The end of the file name tells you whether a module fits:

| Version | End of the file name | Example |
| ------- | -------------------- | ------- |
| 32 bit | `_linux.dll` | `gmsv_mysqloo_linux.dll` |
| 64 bit | `_linux64.dll` | `gmsv_mysqloo_linux64.dll` |

Download the 64-bit variant from the module developer's page and upload it to the same folder via [SFTP](/tutorials/gameserver/establish-sftp-connection). If a module has no 64-bit variant, stay on 32 bit. You do not have to replace normal Workshop addons that only consist of Lua files, models or maps.

## Check which version is running

Enter the following command in the console in your server's dashboard while the server is running:

```text
lua_run print(jit.os, jit.arch)
```

If the output contains `x64`, your server runs on 64 bit. With `x86`, it runs on 32 bit.

> [!NOTE]
> If it still says `x86` after the restart, check in the **Config Editor** that **Automatic updates** is on. Then wait at least five minutes and restart your server once more: if you restart it several times in a row, it does not download an update every time.

## Back to 32 bit

Choose **32 bit** for **Version (32 or 64 bit)** again, save and restart your server. For your own modules, you then need the files ending in `_linux.dll` again.
