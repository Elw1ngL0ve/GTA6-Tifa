# GTA6 Tifa · 蒂法经典战斗服

蒂法替换露西亚，保留杰森和原有游戏进度。适用于 Windows x64、游戏 1.0.2.1。

## 选一个下载器

| 平时从哪里启动游戏 | 点击下载对应的 EXE |
| --- | --- |
| VODKA 图形启动器 | [**VODKA 下载器**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-VODKA-Setup.exe) |
| LarpCity 的 `series-s.cmd` 或 `series-x.cmd` | [**LarpCity 下载器（预览版）**](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/latest/download/GTA6-Tifa-LarpCity-Setup.exe) |

**同一个游戏目录只装一个版本。** 换启动器前，请先用原来的下载器卸载蒂法。两个工具都在原目录安装，沿用原启动入口、存档和缓存，不创建游戏副本。

## V31.7.2 · F10 中文菜单修复

已安装旧版的玩家请退出游戏和启动器，用上方对应的新版下载器点 **一键安装 / 更新**，无需先卸载。两个版本的蒂法配套核心都加入了简体中文菜单，涵盖画面、HDR 特效、未验证选项、操作与按键。部分运行时诊断仍可能显示英文。未修改游戏字幕和原有设置值。

- **VODKA** 跟随启动器语言。选择中文后重启游戏即可。自动模式和 LarpCity 优先读取中文游戏语言，否则跟随 Windows 界面语言。
- **手动指定**　在 `TifaBridge.exe` 旁新建 `Tifa-F10.txt`（LarpCity 在 `bin` 下）。写入 `zh` 强制简体中文，写入 `en` 使用英文，删除文件恢复自动选择。重启游戏生效。系统需有可用的中文字形。
- **着色器预热**　更新核心后首次启动可能重新检查管线，已有缓存仍能复用。无需手动清空缓存。

本次完成了离线字形绘制、语言切换、旧版升级和卸载验证。尚未在游戏内验收。

## 安装、修复和卸载

1. 先用平时的启动器进一次游戏，确认能读到存档，再退出游戏和启动器。首次试用前建议备份存档。
2. 双击上表中对应的下载器，点 **一键安装 / 更新**。如有多套安装，按提示选择平时使用的启动器 EXE 或 CMD。
3. 从原来的入口进入游戏。露西亚出场后会自动换装，按 `Delete` 恢复原外观，按 `Insert` 重新应用。

首次安装缺少模型时，下载器会下载并校验约 98 MiB 的[模型资源包](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.3.1-pc/GTA6-Tifa-VODKA.zip)。两个版本共用这份资源，也可提前把 ZIP 放在下载器旁，无需解压。

启动器更新后若蒂法不再生效，退出后再点一次 **一键安装 / 更新**，工具会检查组件并尝试重新连接。要恢复原核心，请在对应的下载器中点 **卸载**。若旧版提示无法核验更新地址，请直接使用上表的新下载器。

### VODKA

请允许原生模组。安装器会识别启动器和核心，支持改名及自定义路径。它调整配置中的 `paths.larpExe`，将配套运行时放在原核心旁的 `TifaMod` 文件夹。原核心请保留。已装 V31.3.2、V31.5 或 V31.7 可复用模型。

使用 VODKA 0.7.0、0.7.1、0.7.3、0.7.5、0.7.6 的启动器和核心副本做过离线测试。后续版本按接口和依赖判断，无法确认兼容时停止安装。

### LarpCity（预览版）

需要完整的 Windows 版 LarpCity，包含 `BUILD.txt`、`game-dir.txt`、`bin/larp.exe` 和 `bin/launch.ps1`。安装时只切换启动脚本中的核心调用，保留 `larp.exe` 和两个 CMD 入口。卸载时恢复原调用。

**启用蒂法时使用配套的 VODKA 0.7.6 运行时。** LarpCity 原核心的专属功能、插件和画质设置可能表现不同。使用 Windows NVIDIA 版 v1.3.1 和 v1.4-rc.1 完整包中的核心和脚本，配合模拟游戏归档，离线验证了安装、Series S/X 启动参数、重连及卸载。尚未进游戏实测。

## 校验与源码

[两个下载器的 SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.7.2-pc/GTA6-Tifa-SHA256.txt) · [两个下载器的源码和构建说明](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases/download/v31.7.2-pc/GTA6-Tifa-Source.zip) · [全部发布记录](https://github.com/Elw1ngL0ve/GTA6-Tifa/releases)

发布附件中未标启动器名称的 `GTA6-Tifa-Setup.exe`、`Fix`、`Uninstall` 和旧更新清单为早期 VODKA 工具保留。首次安装请用上表中的链接。

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
