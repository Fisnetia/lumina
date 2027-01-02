# Lumina · 流光

基于 [Millennium](https://steambrew.app) 的 Steam 桌面客户端主题，提供液态玻璃与亚克力两种界面材质，背景支持极光、图片、视频及 Wallpaper Engine 壁纸。重新设计了游戏库、导航菜单与好友列表。

[English](README.md)

![Lumina](https://raw.githubusercontent.com/Fisnetia/lumina/assets/cover.webp)

## 安装

在 Millennium 主题库中安装 Lumina，然后在 Millennium 设置的“主题”中选择它。之后的更新由 Millennium 推送。

Windows 用户也可以直接前往[一键安装脚本](https://github.com/Fisnetia/Lumina-Steam-Theme/releases/latest)，一步完成 Millennium、Lumina 主题与配套插件的安装或更新。

## 插件

可选插件 **Lumina Extended** 提供以下功能：

- **直连 Wallpaper Engine 壁纸库**：原地读取壁纸，免复制文件、免每次重选文件夹（支持网页壁纸），并支持刷新壁纸库与快捷打开所在文件夹。
- **商店 / 社区背景**：在网页视图后显示当前壁纸，并根据壁纸亮度自动调节遮罩深浅以保证文字可读。
- **Windows 桌面亚克力**：启用系统 DWM 模糊 / 亚克力（无需再安装 dwmx 插件），*强模糊*模式下底色跟随主题的玻璃着色。
- **状态与恢复**：在壁纸设置卡显示插件版本与壁纸库状态，文件服务异常停止时支持自动恢复与重试。

插件仅在有更新时独立发版：从[最新插件 Release](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1) 下载 `lumina-extended-*.zip`，解压到 `Steam\millennium\plugins`，再在 Millennium 设置的“插件”中启用。

## 常见问题

**主题效果这么多，会影响游戏帧数吗？**

几乎没有影响。动画和壁纸确实用到了 WebGL，但进游戏切离 Steam（或把 Steam 最小化）后，动态效果会自动暂停，不会在后台占显卡资源。

**为什么商店、社区这些网页还是 Steam 原版样子？**

现阶段主要在完善 Steam 客户端本体（游戏库、好友、设置等），商店和社区页的适配后面会逐步补上。如果装了可选插件 [Lumina Extended](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1)，壁纸模式下商店和社区页现在已经能同步显示壁纸。

**为什么每次选 Wallpaper Engine 壁纸都要重新选文件夹？**

纯主题没有直接读写本地硬盘的权限，没法记住目录，只能每次通过文件选择框临时读取（弹窗里的“上传”是浏览器自带文案，文件不会上传到网上）。装上可选插件 [Lumina Extended](https://github.com/Fisnetia/lumina/releases/tag/plugin-v1.3.1) 后就能直接读取壁纸库，不用再反复选目录。

**用起来有点卡、帧数很低怎么办？**

- 如果用的是 Wallpaper Engine 壁纸，可以换一个开销小点的，或者在“背景”设置里调低壁纸帧率。
- 在“界面”设置里把*液态玻璃*换成*亚克力*，显卡开销会更低。
- 检查 Steam 设置里是否开启了“启用网页视图 GPU 加速渲染”。

**菜单和弹窗没有动画？**

主题会跟随系统的动态效果开关。在 Windows **设置 → 辅助功能 → 视觉效果**（Win10 在 **轻松使用 → 显示**）里打开**动画效果**，并确认主题的“动效”设置没有选为*关闭*即可。

---

与 Valve、Steam、Wallpaper Engine 无关联。默认壁纸为第三方插画 by [蝶天希](https://www.pixiv.net/users/13526406)。Scene 由 [webwallgl](https://github.com/oneincase/webwallgl)（MIT）渲染。
