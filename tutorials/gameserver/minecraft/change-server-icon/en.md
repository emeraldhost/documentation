---
slug: "change-server-icon"
language: "en"
title: "How to Change the Server Icon on a Minecraft Java Edition Server"
description: "Upload or remove the server icon of your Minecraft Java Edition server in the Config Editor"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Server Icon"
sort: 24
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-motd", "gameserver/use-file-browser", "gameserver/minecraft/join-server"]
---

The **server icon** is shown left of your server in the multiplayer list. Without a custom image, Minecraft shows its default one. You upload your own icon in the **Config Editor** of your server, without having to prepare the file yourself.

## Upload a server icon

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Choose the Server icon category**\
   On the left under **Settings**, click **Server icon**. There you find the setting **Server list image** with an enlarged preview and a preview in actual size (64 × 64).

3. **Upload an image**\
   Click **Upload image** and choose a file. You can also drag and drop the image into the field. PNG and JPG are allowed.

   Minecraft needs exactly 64 × 64 pixels. If your image has a different size, the Config Editor crops it to a square around the center, scales it to 64 × 64 pixels and stores it as PNG. Below the file name you then see e.g. "512 × 512 pixels, scaled down to 64 × 64".

   ![Config editor, "Server icon" card with the "Server list image" setting, the enlarged preview and the 64 × 64 preview; the "Upload image" button is highlighted](images/01-server-icon.en.webp)

4. **Save the change**\
   In the **Unsaved changes** bar at the bottom, click **Review and save**. If your server is running, the **Save changes** dialog opens. Keep the default **Restart** selected under **When saving** and click **Stop, save and start**.

The server only reads the icon on start. If you choose **No restart**, the new icon only appears after the next restart. If your server is stopped, the change is saved directly and applies on the next start. You can read more about the save options in [Use Config Editor](/tutorials/gameserver/use-config-editor).

> [!NOTE]
> Saving replaces the current `server-icon.png` file with the new image. If you want to keep your old icon, download it first via the [File Manager](/tutorials/gameserver/use-file-browser).

> [!NOTE]
> If you are not the owner of the team, your role needs the **Config Editor** permission, otherwise you do not see the entry in the sidebar.

## Remove the server icon

1. **Open the Server icon category**\
   In the **Config Editor**, open the **Server icon** category.

2. **Remove the image**\
   Under **Server list image**, click **Remove**. The preview then shows **No custom image**.

3. **Save the change**\
   Save the change via **Review and save** as described above.

> [!WARNING]
> Saving deletes the file `server-icon.png` in the root directory of your server. If you want to keep your current icon, download it first via the [File Manager](/tutorials/gameserver/use-file-browser).

## Error messages when uploading

| Message | Cause |
| ------- | ----- |
| "This is not an image. Choose a PNG or JPG file." | The selected file is not an image file. |
| "The image is too large. It may have at most 256 KB." | The file is larger than 10 MB, or the finished 64 × 64 PNG would be larger than 256 KB. |
| "The image could not be read. Try another file." | Your browser could not open the file as an image. |

## Upload the icon via File Manager or SFTP

The icon is stored as the file `server-icon.png` in the root directory of your server. You can also upload this file yourself via the [File Manager](/tutorials/gameserver/use-file-browser) or via [SFTP](/tutorials/gameserver/establish-sftp-connection). In that case nobody converts the image for you: the file must be a PNG with exactly 64 × 64 pixels and be named exactly `server-icon.png`. Restart your server afterwards.

> [!TIP]
> Besides the icon, the server list also shows your server message. To learn how to change it, see [Change MOTD](/tutorials/gameserver/minecraft/change-motd).
