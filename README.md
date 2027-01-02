# Lumina

A theme for the Steam desktop client, built on [Millennium](https://steambrew.app). It offers liquid glass and acrylic materials, with aurora, image, video and Wallpaper Engine backdrops. Redesigned library, nav menus and friends list.

[中文](https://github.com/Fisnetia/lumina/blob/main/README.zh-CN.md)

![Lumina](https://raw.githubusercontent.com/Fisnetia/lumina/assets/cover.webp)

## Installation

Install Lumina from the Millennium theme library, then select it under Themes in Millennium's settings. Updates arrive through Millennium.

For Windows users who want to install or update Millennium, Lumina, and the optional plugin in one step, use the [one-click installer](https://github.com/Fisnetia/Lumina-Steam-Theme/releases/latest).

## Plugin

The optional **Lumina Extended** plugin adds:

- **Direct Wallpaper Engine access**: browse your library in place with no copying and no repeated folder prompt (including web wallpapers), with one-click refresh and open-folder actions.
- **Store & Community backdrop**: shows your current wallpaper behind web pages and adapts dimness to wallpaper brightness for readability.
- **Windows desktop acrylic**: enables DWM desktop blur/acrylic (no separate dwmx plugin needed); in *Strong* mode the tint follows your Glass tint color.
- **Status & recovery**: shows the plugin version and library status on the Wallpaper card, with automatic recovery and a retry button if the local file server stops.

The plugin is released independently when updated—download the latest `lumina-extended-*.zip` from the [latest plugin release](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1), extract it into `Steam\millennium\plugins`, and enable it under Plugins in Millennium's settings.

## FAQ

**This theme looks fancy — will it hurt game performance?**

No worries. It does use WebGL for animations and wallpapers, but as soon as you're in a game and Steam isn't focused (or minimized), live rendering pauses automatically so it won't eat GPU resources in the background.

**Why do Store and Community pages still look like default Steam?**

I'm focusing on polishing the Steam client itself (Library, Friends, Settings, etc.) first, and web pages like Store and Community will come later. If you install the optional [Lumina Extended](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1) plugin, Store and Community can already sync with your wallpaper.

**Why do I have to pick the Wallpaper Engine folder every time?**

On its own, a theme can't directly read or remember local folders, so it has to ask through the folder picker each time (the "upload" label is just a browser prompt—nothing is uploaded). With the optional [Lumina Extended](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1) plugin installed, it reads your Wallpaper Engine library directly with no repeated prompts.

**The theme feels laggy or runs at low FPS**

- If you're using a Wallpaper Engine wallpaper, try a lighter one or lower **Wallpaper FPS** in *Backdrop* settings.
- Switch from *Liquid glass* to *Acrylic* under *Interface* settings—it's much lighter on the GPU.
- Make sure **Enable GPU accelerated rendering in web views** is turned on in Steam's settings.

**Menus and dialogs feel static (no animations)?**

Lumina follows your system's reduced-motion preference. Turn on **Animation effects** in Windows **Settings → Accessibility → Visual effects** (or **Ease of Access → Display** on Windows 10), and make sure animations aren't set to *Off* under Lumina's *Motion* settings.

---

Not affiliated with Valve, Steam or Wallpaper Engine. The default wallpaper is third-party artwork by [蝶天希](https://www.pixiv.net/users/13526406). Scenes are rendered with [webwallgl](https://github.com/oneincase/webwallgl) (MIT).
