# GTA6 Tifa 2.1.6 · 同伴远景修复 / Companion LOD Fix

[**下载 VODKA 安装器 · Download Tifa 2.1.6**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-VODKA-Setup.exe)　·　[ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-VODKA.zip)　·　[SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-SHA256.txt)

Windows x64 · GTA6 1.0.2.1 · VODKA **0.8.1 正式版 / Stable** & **0.9.0-rc.4**

**2.1.6 针对操控杰森时，镜头拉远后蒂法变回露西亚或只剩部分身体的问题。** 现在近、中、远景共用同一套蒂法模型和服装。保留 12 套换装、主控角色的原生头发物理以及五语安装器。

**2.1.6 addresses Tifa reverting to Lucia or appearing incomplete at a distance while you play as Jason.** The mod now keeps the same Tifa mesh and outfit across near, mid and far views. All 12 outfits, native hair physics for the player character and the five-language installer are included.

[中文](#中文) · [English](#english) · [发布说明 / Release notes](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.1.6-pc)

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

### 安装与更新

1. 备份存档，退出游戏和启动器。运行 [GTA6-Tifa-VODKA-Setup.exe](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-VODKA-Setup.exe)。
2. 点 **一键安装 / 更新**。如需指定路径，请选平时使用的 VODKA 启动器。安装器自动匹配正式版或 RC 版核心，已包含所需模型。
3. 用原快捷方式进入游戏。露西亚作为主控或同伴时均可按 `Insert` 启用蒂法。按 `PageDown` 换下一套，按 `PageUp` 返回上一套。首尾循环，杰森保持原样。

从 **2.0.2 或 2.1.0 至 2.1.5** 升级可直接选原目录。**31.x** 的旧安装器可能识别不到新版本，请手动下载一次新版。打开安装器会检查更新，点击安装按钮才会应用。卸载时再打开同一安装器，选择 **卸载**。

### 五语适配

安装器优先使用 Windows 显示语言，未支持的语言回退到英语。游戏中的服装名称和常用模组提示优先跟随启动器的语言设置。游戏本体和 F10 菜单维持原有语言设置。

### 2.1.6 同伴远景修复

- 修正了游戏绘制请求和模型内部细节编号的对应关系，覆盖 HD、MID 和 LOW。露西亚作为同伴时，优先使用三个距离档位都会保留的部件，继续用完整骨骼驱动蒂法。
- 镜头拉远、拉近时，高清部件的卸载和载入不再被当成换装。同伴切换档位时不再触发原有的 5 秒重载等待。
- 同伴可以独立显示蒂法，无需等待主控角色的头发物理输入。游戏主动隐藏或卸载角色时，模组会遵循游戏的可见性设置。

**实机反馈**　两个 VODKA 版本均已编译，尚未在游戏中确认同伴远景效果。如果仍出现切回露西亚或身体缺失，请注明 VODKA 版本、服装、距离和移动方向，附上 `viper.log` 中的 `TIFA READY`、`TIFA OWNER`、`TIFA STREAM` 和 `TIFA LOD373` 行。请先删去日志中的个人路径。

### 2.1.5 改动

- **换装**　保留经典战斗服，新增 11 套蒂法服装。所有造型都使用蒂法的完整模型。旧版的 `T` 键切换已移除。
- **头发物理**　保留蒂法的长发和发尾红扣。启用蒂法时，露西亚的马尾、发圈和短发束统一隐藏。按 `Delete` 可恢复露西亚。
- **安装和更新**　修复部分旧版本升级时报“未识别的版本”的问题。GitHub 接口信息不完整时改读官方清单，仍会核对下载地址和 SHA-256。
- **手臂与长发**　手臂和衣袖使用游戏原生骨骼权重，取消逐帧肩臂补偿。调整后发与手臂的碰撞处理，重点处理向后甩臂的动作，同时加强原角色头饰的隐藏。
- **赛车服**　移除膝盖上凸起的圆形护片，重新贴合膝部饰条。
- **贴图加载**　针对 `Atlas missing or refused`，改从 VODKA 挂载的游戏目录读取贴图，避免与本机 G 盘或 T 盘冲突。提交暂时失败时会重试。

如果贴图报错仍在，请关闭游戏后用同一安装器重新安装，并提供 `viper.log` 中含 `TIFA ATLAS issue` 的行，尤其是 `file` 和 `attempt`。安装器会补齐或修复贴图，内容不符的原文件另存为 `.user-…`。个别动作下头发和衣物仍可能穿插。

## English

### Install and update

1. Back up your saves and close the game and launcher. Run [GTA6-Tifa-VODKA-Setup.exe](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-VODKA-Setup.exe).
2. Click **Install / Update**. If prompted, select your usual VODKA launcher. Setup picks the matching stable or RC core and includes all required models.
3. Start the game from your usual shortcut. Press `Insert` to enable Tifa when Lucia is the player character or a companion. Use `PageDown` for the next outfit and `PageUp` for the previous one. The list wraps in both directions. Jason is unchanged.

To upgrade from **2.0.2** or **2.1.0 through 2.1.5**, select your existing folder. If you use **31.x**, download the new installer once because the old version check can miss this release. Setup checks for updates when opened and applies them when you click **Install / Update**. To remove the mod, reopen Setup and choose **Uninstall**.

### Language support

Setup falls back to English if your Windows display language is unsupported. Outfit names and common mod messages follow the launcher’s language preference when available. The game and its F10 menu keep their own language settings.

### Companion LOD changes in 2.1.6

- Corrected how the mod interprets the game’s draw requests and the model’s internal detail index. When Lucia is your companion, the mod prefers the body components that stay loaded across HD, MID and LOW and keeps the full skeleton for Tifa.
- Moving closer or farther can load or unload HD components. These changes no longer count as outfit changes or trigger the five-second companion reload delay.
- Companion rendering can start without waiting for the player character’s hair simulation. The game still controls when a character is hidden or unloaded.

**In-game feedback**　Both VODKA builds compiled. The companion distance transitions still need in-game confirmation. If you see Lucia or missing body parts, please include your VODKA version, outfit, approximate distance and whether you were moving closer or farther away. The `TIFA READY`, `TIFA OWNER`, `TIFA STREAM` and `TIFA LOD373` lines from `viper.log` are helpful. Remove personal paths before sharing.

### What changed in 2.1.5

- **Outfits**　Classic returns alongside 11 new looks. Every outfit uses Tifa’s full model. The old `T` toggle has been removed.
- **Hair physics**　Tifa keeps her long hair and red tie. The mod hides Lucia’s ponytail, band and shorter strands together. Press `Delete` to restore Lucia.
- **Setup and updates**　Fixed an “Unknown version” error on upgrade. If the GitHub API returns incomplete release details, Setup uses the official manifest and still checks the download URL and SHA-256.
- **Arms and hair**　Arms and sleeves use the game’s native skin weights. Per-frame shoulder and arm offsets have been removed. Hair contact now accounts for backward arm swings, and the mod hides stray head accessories from the original character.
- **Racing suit**　Removed the raised round knee pads and refitted the trim around the knees.
- **Textures**　To address `Atlas missing or refused`, the mod now reads textures from VODKA’s mounted game directory to avoid conflicts with local G: and T: drives. It retries temporary texture submission failures.

If textures still fail, close the game and rerun Setup. When reporting the issue, include the `TIFA ATLAS issue` lines from `viper.log`, especially `file` and `attempt`. Setup restores missing or damaged textures and preserves modified originals with a `.user-…` suffix. Hair and clothing may still clip in some poses.

## 其他启动器 / Other launchers

| 其他启动器 / Other launchers | 独立旧版 / Separate builds | 启动入口 / Start with |
| --- | --- | --- |
| [Larp More Better 0.6.3 Universal](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.3) | [LMB V31.14.2](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LMB-Setup.exe) | `larp-launcher-tifa.exe` |
| [LarpCity](https://git.larpcity.xyz/larpcity/larp) Windows NVIDIA 1.3.1 / 1.4-rc.1 | [LarpCity V31.14.1](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-LarpCity-Setup.exe) | `series-s.cmd` / `series-x.cmd` |

以上两个独立版维持原版本。2.1.6 的同伴远景修复、12 套换装和五语适配仅适用于 VODKA。同一游戏目录只安装一版，更换启动器前先用原安装器卸载。

These two installers are unchanged. The companion LOD changes, 12 outfits and five-language support in 2.1.6 are for VODKA only. Use one edition per game folder. Uninstall the current edition before switching launchers.

<details>
<summary>LMB 与 LarpCity 安装说明 / LMB and LarpCity setup</summary>

**LMB**　先用原版 `larp-launcher.exe` 选择游戏目录，退出后运行 LMB 安装器。如有提示，选原版启动器。保留 `BUILD.txt`、`game-dir.txt` 和 `bin` 目录。用同目录的 `larp-launcher-tifa.exe` 启动并保持原生模组开启。通用版和 Zen 5 核心均保留，Join Wake 仅在蒂法启动的游戏进程中关闭。原版入口和 `env.ini` 保持不变。

**LMB**　Set the game folder in the original `larp-launcher.exe`, close it, then run the LMB installer. Choose the original executable when prompted. Keep `BUILD.txt`, `game-dir.txt` and `bin`. Start `larp-launcher-tifa.exe` with native mods enabled. Both generic and Zen 5 cores are included. Join Wake is disabled only for the game process launched through Tifa. The original launcher and `env.ini` are unchanged.

**LarpCity**　使用 V31.10.0 或更早的离线安装器时，请手动下载上表中的版本。保留原版 `bin/larp.exe`、两个 CMD 和 `game-dir.txt`。安装器按版本选择 `bin/larp-tifa.exe`，卸载会恢复启动脚本。与其冲突的 `protagonist-swap` 会被跳过，文件保留。

**LarpCity**　If you have the V31.10.0 offline installer or earlier, download the installer above manually. Keep `bin/larp.exe`, both CMD files and `game-dir.txt`. Setup selects the matching `bin/larp-tifa.exe` and restores the launch script on uninstall. The conflicting `protagonist-swap` is skipped and its files are preserved.

</details>

## 文件 / Files

[源代码及构建说明 / Source and build guide](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-Source.zip) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.1.6-pc/GTA6-Tifa-SHA256.txt) · [历史版本 / All releases](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases)

`GTA6-Tifa-Setup.exe`、`GTA6-Tifa-Fix.exe` 和 `GTA6-Tifa-Uninstall.exe` 均为同一个 VODKA 安装器的兼容入口，下载一个即可。

`GTA6-Tifa-Setup.exe`, `GTA6-Tifa-Fix.exe` and `GTA6-Tifa-Uninstall.exe` are compatibility names for the same VODKA installer. You only need one.

## 署名与许可 / Credits and licensing

经典战斗服基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。本项目为非官方同人作品。蒂法及《最终幻想 VII》相关角色与美术归 SQUARE ENIX 等权利人所有。素材再分发许可尚未确认。**模型及美术素材禁止商用。**

The Classic outfit is based on A$AP BERG’s [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs). This is an unofficial fan project. Tifa Lockhart and FINAL FANTASY VII characters and artwork belong to SQUARE ENIX and their respective rights holders. Permission to redistribute the art assets has not been confirmed. **No commercial use of the models or artwork.**

上游项目 / Upstream projects · [VODKA](https://github.com/skuza-oss/vodka) · [VIper](https://gitlab.com/viper-mods-group/viper) · [Larp More Better](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.3) · [LarpCity](https://git.larpcity.xyz/larpcity/larp) · [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2)（角色恢复逻辑 / character restoration）

安装器、启动适配器及本项目的程序改动按 GPL-3.0-or-later 提供。各上游组件保留原许可，详见源码包。程序许可不涵盖模型与美术素材。

The installer, launch adapters and our software changes are licensed under GPL-3.0-or-later. Upstream components retain their own licenses, as listed in the source archive. The software license excludes models and artwork.

