# GTA6 Tifa · 蒂法高清双模式 V31.13.1

蒂法替换露西亚，保留杰森和原有游戏进度。支持 Windows x64 和游戏 1.0.2.1。

## 选择平时使用的启动器

| 启动方式 | 下载 | 适用版本 |
| --- | --- | --- |
| VODKA 图形启动器 | [**VODKA 安装器 V31.13.1**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe) | VODKA 0.7.7，保留旧版 0.7.x 检测 |
| LarpCity 的 `series-s.cmd` 或 `series-x.cmd` | [**LarpCity V31.13.1 原生安装器**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LarpCity-Setup.exe) | Windows NVIDIA 官方完整包 1.3.1、1.4-rc.1 · [发布说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v31.13.1-pc) |

### 从 LibertyCity 或 GTA6-Mods.fr 的 1.0.0 包升级

1. 退出游戏和启动器，打开原压缩包里与平时启动方式对应的 EXE。VODKA 用 `VODKA/GTA6-Tifa-VODKA-Setup.exe`，LarpCity 用 `LarpCity/GTA6-Tifa-LarpCity-Setup.exe`。
2. 点一次 **一键安装 / 更新**。网站包中的 VODKA V31.10.2 和 LarpCity V31.10.1 会从 GitHub 获取对应安装器，核对 SHA-256，再由新版继续安装。Windows 可能提示确认运行。若识别出多个目录，请选平时用的启动器。
3. 更新完成后仍从原来的入口进入游戏。首次进入时可能需要等待着色器准备，保留原来的缓存即可。

V31.13.1 起，打开安装器就会自动查询 GitHub。点击安装按钮才会下载并应用新版。两个安装器均已内置高清资源，离线时可安装内置版本。启动游戏本身不会检查更新。

**一个游戏目录只安装一版。** 更换启动方式前先用对应的安装器卸载。本次更新沿用已有启动入口、存档和设置。

## V31.13.1 更新内容

- 默认使用高清经典战斗服。按 `T` 在经典战斗服与露西亚衣柜间切换，衣柜模式保留蒂法头部和发型。按 `Delete` 恢复露西亚，按 `Insert` 重新启用蒂法。
- 经典战斗服按抬臂角度、弯肘幅度和手腕位置修正肩臂形态。叉腰待机会根据手掌与腰侧的距离调整手肘。
- 刘海、侧发和后发分开模拟。更新发束的轮廓和受光方向，减少后发过亮的条纹。发束间以几何开口透光，仍可能有穿模。

两个网站版安装器均已在隔离目录完成升级测试。V31.13.1 的手臂、发型和衣柜效果尚未进游戏验收。

### Updating from the website package

Close the game and launcher. Run the VODKA or LarpCity installer from the 1.0.0 archive and click **一键安装 / 更新** (Install / Update). It downloads the matching installer from GitHub, verifies SHA-256 and continues the upgrade. Use only one edition per game folder. If GitHub is unreachable, use the matching installer linked above when you are back online.

Press `T` for Classic or Lucia’s wardrobe, `Delete` to restore Lucia and `Insert` to enable Tifa. The new installers check for releases when opened. Starting the game alone does not trigger updates.

## 启动器兼容性

### LarpCity

V31.10.0 及更早的离线安装器需手动下载一次新安装器。网站 1.0.0 包已经包含支持在线更新的 V31.10.1 安装器。

- 安装器读取 `BUILD.txt` 并核对 `bin/larp.exe` 的 SHA-256，按版本选择基于对应 LarpCity 源码编译的 `bin/larp-tifa.exe`，不再调用 VODKA 核心。无法匹配时停止安装。
- 保留原版 `larp.exe` 和两个 CMD。安装器在 `bin/launch.ps1` 中切换启动调用，卸载时恢复。请保留 `game-dir.txt` 和原版运行文件。
- F10 菜单和语言由 LarpCity 管理。按程序名绑定的驱动或第三方优化配置可能需要单独匹配 `larp-tifa.exe`。运行蒂法时会跳过冲突的 `protagonist-swap`，保留其文件。

### VODKA

VODKA 0.7.7 使用配套核心。若旧工具提示路径格式错误，请下载上表中的 VODKA 安装器。`GTA6-Tifa-Setup.exe`、`GTA6-Tifa-Fix.exe` 和 `GTA6-Tifa-Uninstall.exe` 是兼容旧版工具的入口，LarpCity 请使用带 LarpCity 名称的安装器。

F10 菜单跟随启动器语言。选中文后重启游戏即可。也可在 `TifaBridge.exe` 旁新建 `Tifa-F10.txt`，写入 `zh` 强制简体中文，写入 `en` 使用英文，删除文件恢复自动选择。部分诊断信息仍可能显示英文。系统需有可用的中文字形。

[发布说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v31.13.1-pc) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.13.1-pc/GTA6-Tifa-SHA256.txt) · [源码与构建说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.13.1-pc/GTA6-Tifa-Source.zip) · [历史版本](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases)

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [LarpCity](https://git.larpcity.xyz/larpcity/larp)、[VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见各版源码包中的许可说明。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
