# GTA6 Tifa 2.1.8 · VODKA 0.9.0 正式版 / Stable

Windows x64 · GTA6 1.0.2.1 · 12 套服装 / 12 outfits

| 启动器 / Launcher | 下载 / Download | 游戏入口 / Launch with |
| --- | --- | --- |
| [VODKA 0.9.0](https://github.com/skuza-oss/vodka/releases/tag/v0.9.0) · 0.8.1 · 0.9.0-rc.4 | [**VODKA 安装器 / Setup 2.1.8**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-VODKA-Setup.exe) · [ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-VODKA.zip) | 原快捷方式 / Your usual shortcut |
| [Larp More Better 0.8.1](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1) | [**LMB 安装器 / Setup 2.1.7**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-LMB-Setup.exe) | `larp-launcher-tifa.exe` |

[中文](#中文) · [English](#english) · [发布说明 / Release notes](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.1.8-pc) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-SHA256.txt) · [程序源码 / Source](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-Source.zip)

**2.1.8 适配 [VODKA 0.9.0 正式版](https://github.com/skuza-oss/vodka/releases/tag/v0.9.0)。** 由 RC.4 升级时，先更新 VODKA，再运行蒂法安装器。保留 12 套服装、头发物理和杰森视角下的睫毛修复。LMB 版仍为 2.1.7。

**2.1.8 supports [VODKA 0.9.0 stable](https://github.com/skuza-oss/vodka/releases/tag/v0.9.0).** When moving from RC.4, update VODKA first, then run Tifa Setup. All 12 outfits, hair physics and the companion eyelash fix are included. LMB remains on Tifa 2.1.7.

| 按键 / Key | 中文 | English |
| --- | --- | --- |
| `PageUp` | 上一套 | Previous outfit |
| `PageDown` | 下一套 | Next outfit |
| `Insert` | 启用蒂法 | Enable Tifa |
| `Delete` | 恢复露西亚 | Restore Lucia |

## 12 套服装 / All 12 outfits

| # | 服装 | Outfit | # | 服装 | Outfit |
| --- | --- | --- | --- | --- | --- |
| 01 | 经典战斗服 | Classic | 07 | 雏菊午后 | Daisy Afternoon |
| 02 | 星海晚礼裙 | Starry Gown | 08 | 赤焰赛车服 | Scarlet Racing Suit |
| 03 | 绯色旗袍 | Crimson Qipao | 09 | 黑领西装 | Black Lapel Suit |
| 04 | 潮汐竞泳衣 | Tidal Swimsuit | 10 | 薄荷网球服 | Mint Tennis |
| 05 | 珊瑚假日 | Coral Holiday | 11 | 黑金夜宴 | Black and Gold |
| 06 | 城市牛仔 | City Denim | 12 | 霓虹街头 | Neon Street |

## 中文

### VODKA 0.9.0 正式版

蒂法专用核心已合入正式版的纹理过滤、反射、管线缓存和鼠标输入改动。安装器会识别官方 0.9.0 启动器和核心。仍使用 0.8.1 时，安装器保留对应的 0.8.1 核心。RC.4 启动器使用新的 0.9.0 核心。

### 杰森视角

- 露西亚作为同伴时，启用蒂法会隐藏原生睫毛和眉毛。游戏重新加载配装后，插件会再次处理这两项。
- 远景和过场的低细节绘制也会处理残留的面部部件。按 `Delete` 恢复露西亚时，插件会还原之前保存的部件。
- 这次更新已经编译，尚未进游戏实测。如果仍有悬浮，请注明启动器版本、镜头距离、是否处于过场，以及切换角色或换装后是否出现。可附截图和 `viper.log` 中的 `TIFA READY`、`TIFA OWNER`、`TIFA STREAM` 行，分享前请删去个人路径。

### VODKA 安装与更新

1. 备份存档并退出游戏和启动器。运行 [VODKA 安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-VODKA-Setup.exe)，选择 **一键安装 / 更新**。如需选路径，指定原来使用的 VODKA 启动器。
2. 2.0.2 和 2.1.0 至 2.1.7 可在原目录更新。使用 31.x 旧版时请手动下载一次新版安装器。安装器内含全部服装。升级启动器后如恢复了原版入口，再运行一次安装器即可重新连接。
3. 用原快捷方式进入游戏。按 `Insert` 启用蒂法，杰森保持原样。卸载时重新打开同一安装器，选择 **卸载**。

VODKA 安装器支持中文、英语、法语、西班牙语和俄语。游戏本体和 F10 菜单保留原有语言设置。独立英语语音包需另行安装。

### LMB 0.8.1 安装与更新

1. 使用 [官方 LMB 0.8.1 Windows x64 完整包](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1)。从 0.6.3 迁移时，先用[旧版蒂法安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LMB-Setup.exe)卸载旧模组，再把新版 LMB 解压到新目录。保留存档和个人设置。
2. 打开官方 `larp-launcher.exe`，选好游戏目录并保存。退出启动器，运行 [LMB 安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-LMB-Setup.exe)，点 **一键安装 / 更新**。如需指定路径，选官方 `larp-launcher.exe`。
3. 用 `larp-launcher-tifa.exe` 启动。支持通用 x86-64-v3 和 Zen 5 核心。启用原生模组并关闭干净启动模式。官方启动器和核心保留在原处。
4. 如果和 VODKA 共用游戏目录，先将 VODKA 蒂法更新到 2.1.8，再装 LMB 版。LMB 会复用内容相同的文件，遇到冲突时保留现有文件。如已卸载 VODKA 版，再运行一次 LMB 安装器可补齐缺失的共享文件。

## English

### VODKA 0.9.0 stable

The Tifa runtime incorporates the stable release’s texture filtering, reflections, pipeline cache and mouse input changes. Setup recognizes the official 0.9.0 launcher and engine. VODKA 0.8.1 keeps its matching engine. The RC.4 launcher uses the new 0.9.0 engine.

### Playing as Jason

- When Lucia is your companion, enabling Tifa hides Lucia’s original eyelashes and eyebrows. The plugin reapplies this when the game reloads the outfit.
- Distant views and low-detail scene draws now handle leftover facial parts. Pressing `Delete` restores the saved parts when switching back to Lucia.
- These builds have been compiled but have not been tested in game. If floating lashes persist, include your launcher version, camera distance and whether it happened during a cutscene, character switch or outfit change. Screenshots and the `TIFA READY`, `TIFA OWNER` and `TIFA STREAM` lines from `viper.log` are useful. Remove personal paths before sharing.

### VODKA

1. Back up your saves and close the game and launcher. Run [VODKA Setup](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-VODKA-Setup.exe) and choose **Install / Update**. Select your usual VODKA launcher if prompted.
2. Upgrade in place from 2.0.2 or 2.1.0 through 2.1.7. For 31.x, download the current installer manually. Setup includes all outfits. If a VODKA update restores the original engine selection, rerun Tifa Setup to reconnect the mod.
3. Use your usual shortcut and press `Insert` to enable Tifa. Jason stays unchanged. To remove the mod, reopen Setup and choose **Uninstall**.

VODKA Setup supports Chinese, English, French, Spanish and Russian. The game and F10 menu keep their own language settings. The optional English voice pack is distributed separately.

### Larp More Better 0.8.1

1. Get the full [official LMB 0.8.1 Windows x64 release](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1). When moving from 0.6.3, remove the old mod with its [previous installer](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LMB-Setup.exe) and extract LMB 0.8.1 into a fresh folder. Keep your saves and settings.
2. Run the official `larp-launcher.exe`, select your game directory, save and close it. Open [LMB Setup](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-LMB-Setup.exe) and click **一键安装 / 更新** (Install / Update). Select the official `larp-launcher.exe` if prompted.
3. Start with `larp-launcher-tifa.exe`. Keep native mods enabled and Clean Launch off. Both x86-64-v3 and Zen 5 are supported. The original launcher and engines stay in place.
4. If you share the game folder with VODKA, update Tifa for VODKA to 2.1.8 first. LMB reuses identical files and leaves conflicting files in place. If removing the VODKA mod deletes shared files, rerun LMB Setup to restore them.

## 旧版与兼容下载 / Legacy downloads

[LarpCity 31.14.1](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.8-pc/GTA6-Tifa-LarpCity-Setup.exe) 维持旧版，适配 Windows NVIDIA 1.3.1 / 1.4-rc.1。使用 `series-s.cmd` 或 `series-x.cmd`。此版不含 2.1.7 和 2.1.8 的改动。  
LarpCity remains on its previous build for Windows NVIDIA 1.3.1 / 1.4-rc.1. Launch via `series-s.cmd` or `series-x.cmd`. It does not include the 2.1.7 or 2.1.8 changes.

`GTA6-Tifa-Setup.exe`、`GTA6-Tifa-Fix.exe` 和 `GTA6-Tifa-Uninstall.exe` 是 VODKA 安装器的兼容文件名，下载一个即可。  
These three compatibility names point to the same VODKA installer. Download only one.

## 署名与许可 / Credits and licensing

经典战斗服基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。本项目为非官方同人作品。蒂法及《最终幻想 VII》相关角色与美术归 SQUARE ENIX 等权利人所有。素材再分发许可尚未确认。**模型及美术素材禁止商用。**

The Classic outfit is based on A$AP BERG’s [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs). This is an unofficial fan project. Tifa Lockhart and FINAL FANTASY VII characters and artwork belong to SQUARE ENIX and their respective rights holders. Permission to redistribute the art assets has not been confirmed. **No commercial use of the models or artwork.**

上游项目 / Upstream projects · [VODKA](https://github.com/skuza-oss/vodka) · [VIper](https://gitlab.com/viper-mods-group/viper) · [Larp More Better](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1) · [LarpCity](https://git.larpcity.xyz/larpcity/larp) · [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2)（角色恢复逻辑 / character restoration）

安装器、启动适配器及本项目的程序改动按 GPL-3.0-or-later 提供。各上游组件保留原许可，详见源码包。程序许可不涵盖模型与美术素材。

The installer, launch adapters and our software changes are licensed under GPL-3.0-or-later. Upstream components retain their own licenses, as listed in the source archive. The software license excludes models and artwork.
