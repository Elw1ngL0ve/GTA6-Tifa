# GTA6 Tifa · 蒂法高清双模式 2.0.2 正式版

在露西亚的故事里使用蒂法，可在经典战斗服和露西亚衣柜之间切换。适用于 Windows x64，游戏版本 1.0.2.1。杰森保持原样。

## VODKA 0.8.1 · 蒂法 2.0.2

[**下载 VODKA 安装器 2.0.2**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe) · [更新说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.0.2-pc)

**从 31.x 升级，请手动下载一次 2.0.2 安装器。** 旧版按数字比较，可能不会提示升级。退出游戏和启动器，选原目录，点「一键安装 / 更新」，无需先卸载。

### 2.0.2 更新

第一人称时，镜头靠近头部会隐藏蒂法的头、头发和发圈，保留身体、手臂和手套。镜头拉远后恢复完整模型。

- 调整卧姿和跑步时的肩部、上臂补偿，减轻骑车握把时的额外侧移。
- 调整远景绘制参数，尝试解决驾驶大型船只拉远镜头时的模型错乱。

已完成离线模型检查和模拟姿势测试，尚未在游戏中确认。近距离第三人称镜头也可能触发头部隐藏，极端动作和远景仍可能出现变形。

### 2.0 的长发改动

- 游戏按蒂法的长发路径和长度解算 134 束导向发，每束 70 个节点。现有发片跟随对应发束，保留原发型和分束。
- 减少弯腰、转身和抬手时的突然跳动、肩背穿插，以及露西亚原发重叠。部分姿势仍可能穿插。
- 柔化阳光下的高光和颗粒感，保留发丝纹理。

**F10 菜单**采用 VODKA 0.8.1 的新版界面，暂未移植旧版中文菜单。

## 选择一个安装器

| 已有启动器 | 下载 | 安装后的入口 |
| --- | --- | --- |
| VODKA 0.8.1、0.7.7、0.7.1 等 | [**VODKA 安装器 2.0.2**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe) | 原 VODKA 快捷方式 |
| [Larp More Better v0.6.3 Universal](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.3) | [**LMB 安装器 V31.14.2**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LMB-Setup.exe) | `larp-launcher-tifa.exe` |
| LarpCity Windows NVIDIA 1.3.1 或 1.4-rc.1 | [**LarpCity 安装器 V31.14.1**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LarpCity-Setup.exe) | 原 `series-s.cmd` 或 `series-x.cmd` |

**同一游戏目录只装一版。** 如需更换启动器，请先退出游戏和启动器，用原来的模组安装器卸载旧版。

## VODKA 安装与更新

1. 备份存档，退出游戏和启动器。
2. 运行 `GTA6-Tifa-VODKA-Setup.exe`，点「一键安装 / 更新」。如需指定路径，选择平常使用的 VODKA 启动器。
3. 用原来的 VODKA 快捷方式进入游戏，切换到露西亚。按 `T` 切换服装模式，按 `Delete` 恢复露西亚，按 `Insert` 重新启用蒂法。

要卸载模组，请再次打开同一个安装器，点击「卸载」。

## LMB 启动闪退修复

V31.14.1 修复了使用 Larp More Better v0.6.3 Universal 点击「开始游戏」后可能闪退的问题。蒂法启动器仅在启动的游戏进程中关闭 Join Wake，通用和 Zen 5 版都生效。原版入口和 `env.ini` 保持不变。

**已安装 31.14.0** 的玩家请退出游戏和启动器，打开原来的 LMB 模组安装器并点「一键安装 / 更新」，也可直接运行[新版安装器](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LMB-Setup.exe)。完成后用 `larp-launcher-tifa.exe` 启动，无需先卸载。

## Larp More Better 安装步骤

1. 准备官方 v0.6.3 Universal Windows x64 完整包，用 `larp-launcher.exe` 选好游戏目录，确认原版可以运行，然后退出游戏和启动器。
2. 运行 `GTA6-Tifa-LMB-Setup.exe`，点「一键安装 / 更新」。如果提示选择启动器，请选原版 `larp-launcher.exe`。保留 `BUILD.txt`、`game-dir.txt` 和 `bin` 目录。
3. 从同目录下新增的 **`larp-launcher-tifa.exe`** 进入游戏，保持原生模组开启。等待着色器准备完成，切换到露西亚。使用原版入口仍可启动原版 LMB。

LMB 版沿用原启动器的画质预设、存档目录和 CPU 选择逻辑，配套通用和 Zen 5 两个核心。安装器按发行包识别文件，其他版本或自行替换过核心的安装目录可能无法识别。此版基于 LMB 源码单独编译，使用其 Rust Opus 解码路径。在隔离环境中关闭 Join Wake 后，游戏越过了此前的闪退点。读档和长时间游玩尚未验证。

## 游戏内切换和更新

- `T` 在高清经典战斗服与露西亚衣柜间切换。衣柜模式保留蒂法的头部和发型。
- `Delete` 恢复露西亚，`Insert` 重新启用蒂法。其他主角替换模组可能冲突。某些动作下头发和衣物可能穿插。
- 打开安装器会自动检查 GitHub。点「一键安装 / 更新」后下载对应版本，核对 SHA-256 并继续安装。三个安装器都内置所需模型，可离线安装。仅启动游戏不会更新。
- LibertyCity 和 GTA6-Mods.fr 的历史附件可能较旧。请从本页下载相应安装器。

## English

**[Download Tifa 2.0.2 for VODKA](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe)** · [Release notes](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.0.2-pc)

When the camera moves close to Tifa’s head, the mod hides her head, hair and hair tie while keeping her body, arms and gloves visible. Pulling back restores the full model. This update also adjusts shoulder and upper-arm deformation during running, reclining and riding, and changes distant rendering for wide boat cameras.

Offline mesh checks and simulated poses only. Close third-person views can also trigger the mask. Extreme poses and distant views may still show distortion.

**If you're on 31.x, download the 2.0.2 installer manually once.** Older installers may miss the update because of the change in version numbering. Run Install / Update in your existing folder.

The game now simulates Tifa’s hair using 134 guides with 70 nodes each. Each section follows its matching guide. This reduces sudden jumps, clipping around the shoulders and overlap with Lucia’s hair. Highlights are softer in direct sunlight. Some poses can still cause clipping.

This edition bundles VODKA 0.8.1 and still supports older launchers including 0.7.1 and 0.7.7. The installer replaces only shaders it recognizes as belonging to Tifa. The new F10 menu does not yet include the previous Chinese translation. The LMB installer remains at V31.14.2 and LarpCity at V31.14.1.

Choose **one** installer in the table above for Windows x64 and game build 1.0.2.1. Back up your save. Close the game and launcher. Click **一键安装 / 更新** (Install / Update) and select your usual launcher if prompted. To change editions, uninstall the previous one first with **卸载** (Uninstall).

For **Larp More Better v0.6.3 Universal**, first set the game path in the original `larp-launcher.exe`. Run `GTA6-Tifa-LMB-Setup.exe` and select the original launcher. After installation, open **`larp-launcher-tifa.exe`** in the same folder with native mods enabled. The original launcher remains available. This build includes generic and Zen 5 engines and uses the Rust Opus decoder. V31.14.1 addresses a crash after pressing Play by disabling Join Wake only for the game process launched by Tifa. Leave `env.ini` unchanged. To upgrade from 31.14.0, close the game and launcher and run Install / Update in the LMB installer. An isolated startup run with Join Wake off passed the previous crash point. Save loading and extended gameplay remain untested.

VODKA and LarpCity users can keep their usual shortcuts. Switch to Lucia and press `T` to toggle Classic and wardrobe mode, `Delete` to restore Lucia or `Insert` to bring Tifa back. Open the installer to check for updates and click **Install / Update** to apply them.

## 其他启动器说明

### LarpCity

V31.10.0 及更早的离线安装器需手动下载一次新安装器。网站 1.0.0 包已经包含支持在线更新的 V31.10.1 安装器。

- 安装器读取 `BUILD.txt` 并核对 `bin/larp.exe` 的 SHA-256，按版本选择基于对应 LarpCity 源码编译的 `bin/larp-tifa.exe`，不再调用 VODKA 核心。无法匹配时停止安装。
- 保留原版 `larp.exe` 和两个 CMD。安装器在 `bin/launch.ps1` 中切换启动调用，卸载时恢复。请保留 `game-dir.txt` 和原版运行文件。
- F10 菜单和语言由 LarpCity 管理。按程序名绑定的驱动或第三方优化配置可能需要单独匹配 `larp-tifa.exe`。运行蒂法时会跳过冲突的 `protagonist-swap`，保留其文件。

### VODKA

若旧工具提示路径格式错误，请下载上表中的 VODKA 安装器。`GTA6-Tifa-Setup.exe`、`GTA6-Tifa-Fix.exe` 和 `GTA6-Tifa-Uninstall.exe` 是兼容旧版工具的入口，LarpCity 请使用带 LarpCity 名称的安装器。

[发布说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v2.0.2-pc) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.0.2-pc/GTA6-Tifa-SHA256.txt) · [源码与构建说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v2.0.2-pc/GTA6-Tifa-Source.zip) · [历史版本](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases)

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [Larp More Better](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.3)、[LarpCity](https://git.larpcity.xyz/larpcity/larp)、[VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见各版源码包中的许可说明。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**

