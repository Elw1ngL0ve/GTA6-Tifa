# GTA6 Tifa · 蒂法经典战斗服

蒂法替换露西亚，保留杰森和原有游戏进度。适用于 Windows x64、游戏 1.0.2.1。

## 选择平时使用的启动器

| 启动方式 | 下载 | 适用版本 |
| --- | --- | --- |
| VODKA 图形启动器 | [**VODKA 下载器 V31.9.0**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe) | 沿用 0.7.x 检测，已在 0.7.6 离线验证升级和重装 |
| LarpCity 的 `series-s.cmd` 或 `series-x.cmd` | [**LarpCity V31.9.0 原生离线安装器**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LarpCity-Setup.exe) | Windows NVIDIA 官方完整包 1.3.1、1.4-rc.1 · [发布说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v31.9.0-pc) |

**同一个游戏目录只装一个版本。** 换启动器前，请先用原来的安装器卸载蒂法。两款工具都在原目录安装，保留原启动入口、存档和缓存，不创建游戏副本。

## 安装、修复和卸载

1. 用平时的入口启动一次游戏，确认能读到存档，然后退出游戏和启动器。首次试用建议备份存档。
2. 运行表中对应的 EXE，点 **一键安装 / 更新**。有多个目标时，按提示选择平时用的 EXE 或 CMD。
3. 继续从原来的入口进游戏。露西亚出场后会自动换装，按 `Delete` 恢复原外观，按 `Insert` 重新应用。

启动器更新后若蒂法未生效，退出后再点一次 **一键安装 / 更新**。要恢复原版，请用对应安装器点 **卸载**。更换核心后首次启动可能重新检查或编译部分着色器，无需手动清空缓存。

## V31.9.0 更新内容

- 还原近景和中景模型中被单独撑大的右上臂，调整三档模型的双臂骨骼权重，减少屈肘时袖子和护甲的拉伸。大角度屈肘仍有挤压，叉腰待机效果有待游戏内确认。
- 修复卸载后仅剩日志时，安装器因找不到 `TifaMod/install.json` 而中断的问题。无需手动删除日志。遇到未知组件时，安装器会保留文件并提示路径。

VODKA 和 LarpCity 均已在隔离目录验证从 V31.8.1 覆盖升级、卸载留日志后重装，以及保留原有存档和缓存。大归档使用等长占位文件。

## LarpCity V31.9.0 · 原生预览版

已装 V31.8 或 V31.8.1 的玩家请重新下载上表中的 V31.9.0 离线安装器，退出游戏和启动器，点击 **一键安装 / 更新**，无需先卸载。

- 安装器读取 `BUILD.txt` 并核对 `bin/larp.exe` 的 SHA-256，按版本选择基于对应 LarpCity 源码编译的 `bin/larp-tifa.exe`，不再调用 VODKA 核心。无法匹配时停止安装。
- 保留原版 `larp.exe` 和两个 CMD。安装器在 `bin/launch.ps1` 中切换启动调用，卸载时恢复。请保留 `game-dir.txt` 和原版运行文件。
- F10 菜单和语言由 LarpCity 管理。按程序名绑定的驱动或第三方优化配置可能需要单独匹配 `larp-tifa.exe`。运行蒂法时会跳过冲突的 `protagonist-swap`，保留其文件。

## VODKA V31.9.0

已在 VODKA 0.7.6 上离线验证 V31.7.2 和 V31.8.1 直接升级至 V31.9.0。

首次安装缺少模型时，VODKA 下载器会下载并校验约 98 MiB 的[模型资源包](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.3.1-pc/GTA6-Tifa-VODKA.zip)。也可提前把 ZIP 放在下载器旁，无需解压。

F10 菜单跟随启动器语言。选中文后重启游戏即可。也可在 `TifaBridge.exe` 旁新建 `Tifa-F10.txt`，写入 `zh` 强制简体中文，写入 `en` 使用英文，删除文件恢复自动选择。部分诊断信息仍可能显示英文。系统需有可用的中文字形。已离线验证字形绘制、语言切换、升级和卸载，尚未在游戏内验收。

[查看发布说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/tag/v31.9.0-pc) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.9.0-pc/GTA6-Tifa-SHA256.txt) · [源码与构建说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.9.0-pc/GTA6-Tifa-Source.zip) · [全部发布记录](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases)

发布附件中未标启动器名称的 `GTA6-Tifa-Setup.exe`、`Fix`、`Uninstall` 和更新清单为早期 VODKA 工具保留。LarpCity 玩家请使用上表的 V31.9.0。

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [LarpCity](https://git.larpcity.xyz/larpcity/larp)、[VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见各版源码包中的许可说明。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
