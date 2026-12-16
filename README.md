# GTA6 Tifa VODKA · 蒂法经典战斗服 V31.7

[**下载一键安装 / 更新工具**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-Setup.exe)

适用于 Windows x64、游戏 1.0.2.1 和官方 VODKA **0.7.6 / 0.7.5**。蒂法替换露西亚，保留杰森和原来的游戏进度。

### 安装和更新

1. 首次使用时，先用 [VODKA 0.7.6](https://github.com/skuza-oss/vodka/releases/tag/v0.7.6) 正常进入游戏，确认能读到存档。允许原生模组，再退出游戏和启动器。
2. 双击 `GTA6-Tifa-Setup.exe`，点 **一键安装 / 更新**。如果电脑上有多套启动器，按提示选择平时玩的 `vodka-launcher.exe`。
3. 从完成提示里的 VODKA 启动游戏。露西亚加载后会自动换装。按 `Delete` 恢复原外观，按 `Insert` 重新应用。

以后打开同一个工具，点同一个按钮就能检查 GitHub 正式版。已有 V31.5 或 V31.3.2 可直接更新，复用模型。首次安装缺少资源时，工具会下载并校验约 98 MiB 的 V31.3.1 资源包。迁移 V31.3 或 V31.3.1 独立版时，确认后移除旧入口，旧存档和缓存单独保留在同级 `GTA6-Tifa-313-保留-…` 文件夹。

如果旧工具提示无法连接 GitHub 或返回 403，请使用本页顶部的下载链接。V31.7 在版本查询接口不可用时会自动读取同一仓库的最新发布清单，核对下载地址、文件大小和 SHA-256 后再继续。

### V31.7 改动

- 配套核心更新至 VODKA 0.7.6，保留 0.7.5 启动器支持。
- 启动器更新后如果切回安装时的原核心，再点一次安装 / 更新即可校验组件并重新连接。手动改选其他核心时会提示检查路径。
- 参考露西亚的手臂骨骼权重调整弯肘和旋转动作。调整面部材质取样位置，尝试消除自拍时固定在脸颊的暗纹。已做离线验证，游戏内效果仍待实测。

### 进游戏仍是原版露西亚

先看 **设置 → 文件夹 → VODKA 核心**，路径应以 `TifaBridge.exe` 结尾。若出现 `vodka.exe`，退出启动器后运行一键安装 / 更新。确认启用了原生模组，在露西亚出场、过场动画结束后按一次 `Insert`。仍无变化时，从 **日志 → 打开日志文件夹** 查看 `launcher.log`，反馈最近一次启动中的 `[Tifa V31.7]`、`TIFA READY`、`TIFA STREAM` 和报错行，分享前请遮盖个人路径。

### 卸载和兼容性

退出游戏和启动器，打开安装器点 **卸载**，选择安装时的原启动器。工具恢复原核心，保留存档、缓存、设置和其他模组。安装器只修改配置中的 `paths.larpExe`，把配套核心放在原核心旁的 `TifaMod` 文件夹，游戏适配文件放在原游戏目录。请保留原核心和启动器。

需要 SDL3 3.4.20、D3D12 Agility SDK 1.620.2、.NET Framework 4.8 和支持 x86-64-v3 的处理器。游戏与核心目录需要可写。游戏会正常自动存档，手动存档前可按 `Delete` 恢复原外观。蒂法运行时跳过冲突的 `protagonist-swap` 插件，保留其文件。

### 下载与源码

[含源码的安装包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.7-pc/GTA6-Tifa-VODKA.zip) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.7-pc/GTA6-Tifa-VODKA.zip.sha256) · [最新 ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip) · [版本清单](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa.json)

安装和更新使用同一份程序。ZIP 内的 `Source.zip` 包含配套程序源码与构建说明。自动化工具可从版本清单读取 `url`、`size_bytes` 和 `sha256`。

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
