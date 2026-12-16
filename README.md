# GTA6 Tifa VODKA · 蒂法经典战斗服

[**下载一键安装 / 更新工具 V31.7.1（Windows x64，约 20 MB）**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-Setup.exe)

蒂法替换露西亚，保留杰森和原有游戏进度。适用于游戏 1.0.2.1。**这次更新的是安装器，角色和配套运行时沿用 V31.7。** 已安装 V31.7 的玩家也可以直接运行新工具修复安装。

## 三步安装或更新

1. 先用平时的 VODKA 确认能读取存档、已允许原生模组，然后退出游戏和启动器。
2. 双击 `GTA6-Tifa-Setup.exe`，点 **一键安装 / 更新**。工具会自动查找启动器、核心和已安装的蒂法。若有多套安装无法区分，按提示选择平时使用的启动器 EXE，即使改过文件名也可以。
3. 仍从原启动器进入游戏。露西亚出场后会自动换装，按 `Delete` 恢复原外观，按 `Insert` 重新应用。

首次安装缺少模型时，工具会从本仓库下载并校验约 98 MiB 的 [V31.3.1 资源包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.1-pc/GTA6-Tifa-VODKA.zip)。也可提前把这个 ZIP 放在安装器旁边，无需解压。已有 V31.3.2、V31.5 或 V31.7 可复用模型。迁移 V31.3 或 V31.3.1 独立版时，确认后移除旧入口，旧进度及缓存保留在同级 `GTA6-Tifa-313-保留-…` 文件夹。

## V31.7.1 的适配范围

- 分别识别启动器和原核心。已知构建按文件哈希匹配，其他构建检查 Windows x64 程序、版本字段、启动参数、配置及环境变量标记。无法识别或依赖不兼容时停止安装。
- 沿用原存档、配置、缓存和启动入口。原核心保留在原处，蒂法使用配套的 0.7.6 运行时。原着色器不匹配时，会在 `TifaMod` 中放置配套副本。
- 启动器更新后若切回原核心，重新点 **一键安装 / 更新** 即可恢复关联。工具还能修复缺失的桥接程序、蒂法 DLL、配套核心或适配镜像。检测到手动选择的其他核心或被修改的组件时会提示检查。

**离线验证**使用了 VODKA 0.7.0、0.7.1、0.7.3、0.7.5 和 0.7.6 的启动器与核心副本，覆盖安装、升级、重复运行、修复、回滚、卸载和启动参数检查。使用配套依赖及模拟游戏归档，未进游戏实测。后续版本只做过模拟接口测试，实际兼容性取决于启动参数和依赖。

## 常见问题

**进游戏仍是露西亚**　检查设置中的 VODKA 核心路径是否以 `TifaBridge.exe` 结尾。若切回原核心，请退出后运行一键安装 / 更新。确认已允许原生模组，在露西亚出场且过场动画结束后按一次 `Insert`。仍无变化时，可从启动器日志目录查看 `launcher.log`，搜索 `[Tifa V31.7]`、`TIFA READY`、`TIFA STREAM` 和报错行。分享前请遮盖个人路径。

**旧版更新提示 403**　直接使用本页顶部链接。版本查询接口不可用时，安装器也会尝试读取 GitHub 最新发布清单。

**卸载**　退出游戏和启动器，打开安装器点 **卸载**。工具恢复原核心，保留存档、缓存、设置和其他模组。安装时仅调整启动器配置中的 `paths.larpExe`，配套运行时放在原核心旁的 `TifaMod` 文件夹，游戏适配文件放在原游戏目录。请保留原核心和启动器。

需要 SDL3 3.4.20、D3D12 Agility SDK 1.620.2、.NET Framework 4.8 和支持 x86-64-v3 的处理器。游戏与核心目录需要可写。游戏会正常自动存档，手动存档前可按 `Delete` 恢复原外观。蒂法运行时跳过冲突的 `protagonist-swap` 插件，保留其文件。

## 文件与源码

[含 Source.zip 的 V31.7.1 安装包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.7.1-pc/GTA6-Tifa-VODKA.zip) · [SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.7.1-pc/GTA6-Tifa-VODKA.zip.sha256) · [最新安装包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip) · [更新清单](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa.json)

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
