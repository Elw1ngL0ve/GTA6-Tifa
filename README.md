# GTA6 Tifa 2.1.15 · VODKA 0.8.1 / 0.9.2

Windows x64 · GTA6 1.0.2.1 · 12 套服装 / 12 outfits

| 启动器 / Launcher | 下载 / Download | 游戏入口 / Launch with |
| --- | --- | --- |
| [VODKA 0.9.2](https://git.gtahub.st/skuza/vodka/releases/tag/v0.9.2) · 0.9.1 · 0.9.0 · 0.8.1 · 0.9.0-rc.4 | [**VODKA 安装器 / Setup 2.1.15**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA-Setup.exe) · [ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA.zip) | 原快捷方式 / Your usual shortcut |
| [Larp More Better 0.8.1](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1) | [**LMB 安装器 / Setup 2.1.7**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-LMB-Setup.exe) | `larp-launcher-tifa.exe` |

[中文](#中文) · [English](#english) · [发布说明 / Release notes](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.1.15-pc) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-SHA256.txt) · [程序源码 / Source](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-Source.zip)

**蒂法 2.1.15 更新（VODKA 版）** · 针对 [#3](https://github.com/Elw1ngL0ve/GTA6-Tifa/issues/3) 调整头颈前伸和站立时的手臂姿势。扶腰时按当前服装的腰侧轮廓调整手掌和手肘，保留蒂法原有身材。手臂修正限于空手、非乘车的低速姿势。可从 2.1.14 原位更新，沿用 1.0.2 语音。本机已在 VODKA 0.9.2 启动游戏，日志显示 `TIFA READY V2.1.15-HD`，并记录了颈部、双臂、腰侧和双手的采样。实际站姿和扶腰贴合度仍待画面确认。反馈时请附上同一动作的侧面截图和 `viper.log` 中相邻的 `TIFA POSTURE387` 记录。

**英语语音可选。** 先安装角色，再运行[新版语音下载器](https://github.com/Elw1ngL0ve/GTA6-Tifa-Voice/releases/download/v1.0.2/TifaVoiceDownloader.exe)，选择平时启动游戏的 `vodka-launcher.exe`，点“下载并启用英文语音”。下载器 1.0.2.3 可自动更新至 1.0.2.4，更早版本请手动下载。已有 1.0.2 语音可直接复用。请勿运行旧压缩包内的 TifaVoice102.exe。

**Tifa 2.1.15 for VODKA** · Addresses [#3](https://github.com/Elw1ngL0ve/GTA6-Tifa/issues/3) with a pose-dependent neck adjustment and more relaxed arms. The hand and elbow follow the dressed waist during hand-on-hip poses. Body proportions are unchanged. Arm adjustments apply at low speed while unarmed and on foot. Upgrade over 2.1.14 and keep existing 1.0.2 audio. A local launch on VODKA 0.9.2 logged `TIFA READY V2.1.15-HD` and samples for the neck, both arms, waist and palms. Standing posture and palm contact still need visual confirmation. Please include a side view and adjacent `TIFA POSTURE387` lines from `viper.log` in reports.

**Optional English voice.** Install the character first. Run the [updated voice downloader](https://github.com/Elw1ngL0ve/GTA6-Tifa-Voice/releases/download/v1.0.2/TifaVoiceDownloader.exe), select your usual `vodka-launcher.exe` and click **Download and enable**. Downloader 1.0.2.3 can update to 1.0.2.4 automatically. Replace earlier versions manually. Existing 1.0.2 audio is reused. Skip the older TifaVoice102.exe inside the ZIPs.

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

### VODKA 0.9.2

安装器会识别官方 0.9.2 启动器和核心。0.9.x 使用 0.9.2 核心，0.8.1 继续使用配套的 0.8.1 核心。升级时保留现有着色器缓存。

### 撞倒与起身

当主控或同伴被撞倒、再起身时，插件会重新检查角色、两处模型部件和可见性。在这些信息仍然匹配时，插件会短暂保留蒂法，等待姿势恢复。碰撞和起身动作照常进行。如果仍然闪回露西亚，请说明当时由谁操控、使用哪个视角，并附上附近的 `TIFA IMPACT382` 日志（如有）。

### 杰森视角下的同伴

- 操控杰森时，按 `Insert` 可将同伴露西亚替换为蒂法。按 `Delete` 恢复露西亚。插件继续处理原生睫毛与眉毛的遮挡。
- 切换远近景时，游戏会精简骨骼表。2.1.9 将蒂法的上下身分别映射到当前帧和上一帧可用的骨骼上，避免手臂、头发和躯干跟随错误的关节。
- 本机由 2.1.8 升级时先恢复了旧语音定制版的原桥接程序和核心。2.1.14 直接升级及同伴表现仍待确认。如果遇到变形，请在 [Issue #3](https://github.com/Elw1ngL0ve/GTA6-Tifa/issues/3) 说明启动器版本、服装、距离以及当时在步行还是乘车。请附截图和 `viper.log` 中的 `TIFA READY`、`TIFA SKIN381`、`TIFA LOD373` 行，分享前删去个人路径。

### VODKA 安装与更新

1. 备份存档并退出游戏和启动器。运行 [VODKA 安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA-Setup.exe)，选择 **一键安装 / 更新**。如需选路径，指定原来使用的 VODKA 启动器。
2. 2.0.2 和 2.1.0 至 2.1.8 可在原目录更新。使用 31.x 旧版时请手动下载一次新版安装器。安装器内含全部服装。升级启动器后如恢复了原版入口，再运行一次安装器即可重新连接。
3. 用原快捷方式进入游戏。按 `Insert` 启用蒂法，杰森保持原样。卸载时重新打开同一安装器，选择 **卸载**。

VODKA 安装器支持中文、英语、法语、西班牙语和俄语。游戏本体和 F10 菜单保留原有语言设置。本安装器不含英语语音包。

### LMB 0.8.1 安装与更新

1. 使用 [官方 LMB 0.8.1 Windows x64 完整包](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1)。从 0.6.3 迁移时，先用[旧版蒂法安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LMB-Setup.exe)卸载旧模组，再把新版 LMB 解压到新目录。保留存档和个人设置。
2. 打开官方 `larp-launcher.exe`，选好游戏目录并保存。退出启动器，运行 [LMB 安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-LMB-Setup.exe)，点 **一键安装 / 更新**。如需指定路径，选官方 `larp-launcher.exe`。
3. 用 `larp-launcher-tifa.exe` 启动。支持通用 x86-64-v3 和 Zen 5 核心。启用原生模组并关闭干净启动模式。官方启动器和核心保留在原处。
4. **LMB 2.1.7 和 VODKA 2.1.15 的角色插件不同，不能混装到同一游戏目录。** 如果两个启动器正在共用蒂法 2.1.7 的插件，升级 VODKA 版前请先用 LMB 安装器移除 LMB 版。需要继续共用时，可保留 [VODKA 版 2.1.8](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.1.8-pc) 和 LMB 版 2.1.7。

## English

### VODKA 0.9.2

Setup recognizes the official 0.9.2 launcher and player. The 0.9.x branch uses the 0.9.2 runtime. The 0.8.1 branch retains its matching runtime. Existing shader caches are preserved.

### Knockdowns and recovery

When Tifa falls or gets back up, the plugin checks the actor, both mesh parts and their visibility. It keeps Tifa visible through a short pose change while those checks pass. Collision physics and recovery animations are unchanged. If you still see Lucia, please mention who you were playing as and which camera you used. Include nearby `TIFA IMPACT382` lines from the log if available.

### Playing as Jason

- Press `Insert` to replace Lucia with Tifa while she is your companion. Press `Delete` to restore Lucia. The plugin continues to hide Lucia’s original lashes and eyebrows while Tifa is active.
- The game uses fewer bones at a distance. Version 2.1.9 maps Tifa’s upper and lower body to the bones available in the current and previous frames to keep her arms, hair and torso aligned.
- Direct upgrades from 2.1.14 and companion rendering still need confirmation. If you see distortion, please post in [Issue #3](https://github.com/Elw1ngL0ve/GTA6-Tifa/issues/3) with your launcher version, outfit, approximate distance and whether you were on foot or in a vehicle. A screenshot and the `TIFA READY`, `TIFA SKIN381` and `TIFA LOD373` lines from `viper.log` help. Remove personal paths before sharing.

### VODKA

1. Back up your saves and close the game and launcher. Run [VODKA Setup](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA-Setup.exe) and choose **Install / Update**. Select your usual VODKA launcher if prompted.
2. Upgrade in place from 2.0.2 or 2.1.0 through 2.1.8. For 31.x, download the current installer manually. Setup includes all outfits. If a VODKA update restores the original engine selection, rerun Tifa Setup to reconnect the mod.
3. Use your usual shortcut and press `Insert` to enable Tifa. Jason stays unchanged. To remove the mod, reopen Setup and choose **Uninstall**.

VODKA Setup supports Chinese, English, French, Spanish and Russian. The game and F10 menu keep their own language settings. The installer does not include English voice files.

### Larp More Better 0.8.1

1. Get the full [official LMB 0.8.1 Windows x64 release](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1). When moving from 0.6.3, remove the old mod with its [previous installer](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LMB-Setup.exe) and extract LMB 0.8.1 into a fresh folder. Keep your saves and settings.
2. Run the official `larp-launcher.exe`, select your game directory, save and close it. Open [LMB Setup](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-LMB-Setup.exe) and click **一键安装 / 更新** (Install / Update). Select the official `larp-launcher.exe` if prompted.
3. Start with `larp-launcher-tifa.exe`. Keep native mods enabled and Clean Launch off. Both x86-64-v3 and Zen 5 are supported. The original launcher and engines stay in place.
4. **LMB 2.1.7 and VODKA 2.1.15 use different character plugins and cannot share one game folder.** If both launchers currently share the 2.1.7 plugin, remove the LMB edition with its installer before upgrading the VODKA edition. To keep sharing the same files, stay on [Tifa 2.1.8 for VODKA](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.1.8-pc) and Tifa 2.1.7 for LMB.

## 旧版与兼容下载 / Legacy downloads

[LarpCity 31.14.1](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-LarpCity-Setup.exe) 维持旧版，适配 Windows NVIDIA 1.3.1 / 1.4-rc.1。使用 `series-s.cmd` 或 `series-x.cmd`。此版不含本次 VODKA 的改动。  
LarpCity remains on its previous build for Windows NVIDIA 1.3.1 / 1.4-rc.1. Launch via `series-s.cmd` or `series-x.cmd`. The 2.1.15 changes apply only to VODKA.

安装或更新请下载 [**GTA6-Tifa-VODKA-Setup.exe**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA-Setup.exe)。`GTA6-Tifa-Setup.exe` 和 `GTA6-Tifa-Fix.exe` 兼容旧的更新入口。**仅在要卸载时运行 `GTA6-Tifa-Uninstall.exe`**，它会自动进入卸载流程。

For installation or updates, get [**GTA6-Tifa-VODKA-Setup.exe**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.15-pc/GTA6-Tifa-VODKA-Setup.exe). The Setup and Fix aliases support older updaters. **Run `GTA6-Tifa-Uninstall.exe` only to remove the mod.** It starts the uninstall process automatically.

## 署名与许可 / Credits and licensing

经典战斗服基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。本项目为非官方同人作品。蒂法及《最终幻想 VII》相关角色与美术归 SQUARE ENIX 等权利人所有。素材再分发许可尚未确认。**模型及美术素材禁止商用。**

The Classic outfit is based on A$AP BERG’s [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs). This is an unofficial fan project. Tifa Lockhart and FINAL FANTASY VII characters and artwork belong to SQUARE ENIX and their respective rights holders. Permission to redistribute the art assets has not been confirmed. **No commercial use of the models or artwork.**

上游项目 / Upstream projects · [VODKA](https://github.com/skuza-oss/vodka) · [VIper](https://gitlab.com/viper-mods-group/viper) · [Larp More Better](https://github.com/larp-more-better/larp-more-better/releases/tag/v0.8.1) · [LarpCity](https://git.larpcity.xyz/larpcity/larp) · [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2)（角色恢复逻辑 / character restoration）

安装器、启动适配器及本项目的程序改动按 GPL-3.0-or-later 提供。各上游组件保留原许可，详见源码包。程序许可不涵盖模型与美术素材。

The installer, launch adapters and our software changes are licensed under GPL-3.0-or-later. Upstream components retain their own licenses, as listed in the source archive. The software license excludes models and artwork.
