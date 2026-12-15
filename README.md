# GTA6 Tifa VODKA | 蒂法经典战斗服 V31.3.2

把 GTA6 PC 版的露西亚替换成蒂法。**从原来的 VODKA 启动，继续原来的进度。** 支持 Windows x64、游戏 1.0.2.1 和 VODKA 0.7.5。

[**下载安装器**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.2-pc/GTA6-Tifa-Setup.exe)　·　[**已装 V31.3 / V31.3.1？下载修复补丁**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.2-pc/GTA6-Tifa-Fix.exe)　·　[一键卸载](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.2-pc/GTA6-Tifa-Uninstall.exe)

### 新安装

退出游戏和启动器，打开 `GTA6-Tifa-Setup.exe`，点「安装」，选平时能读到进度的 `vodka-launcher.exe`。装完照常启动。无需选择安装位置，不会再建一套游戏或另开空存档。

首次安装自动从本项目 V31.3.1 发布包获取约 98 MiB 的资源，只读取校验通过的组件，不运行旧安装器。如果已解压旧包，把新版 EXE 放到旧包的 `Files` 文件夹旁边即可离线安装。请勿运行旧的 `TifaSetup.exe`。

### 已经装了旧独立版，打开却要重玩

原进度通常还在原启动器里。**先别删旧目录。** 把补丁放在旧独立版目录外，退出游戏和两个启动器，打开补丁点「安装」。

1. 先选平时能读取原进度的 `vodka-launcher.exe`。
2. 再选旧的 `GTA6-Tifa-313\vodka-launcher.exe`。

补丁直接使用旧版资源。成功后移除旧独立入口和已核对的资源链接。以后用原启动器继续玩。旧独立版另玩的进度、缓存和设置留在同级 `GTA6-Tifa-313-保留-…` 文件夹，进度在其中的 `data` 目录，两边存档不会合并或覆盖。

### 卸载

退出游戏和启动器，打开安装器点「卸载」，选择安装时使用的启动器。工具切回原核心，按清单移除蒂法文件，保留进度、缓存、玩家调整的设置和其他 MOD。单独下载的卸载工具也支持旧独立版。

### 使用说明

- 需要已正常使用过的 [VODKA 0.7.5](https://github.com/skuza-oss/vodka/releases/tag/v0.7.5)、SDL3 3.4.20、D3D12 Agility SDK 1.620.2、.NET Framework 4.8 和支持 x86-64-v3 的处理器。启用原生模组。游戏和核心目录需要可写。
- 仅切换启动器配置中的 `paths.larpExe`。配套核心位于原核心旁的 `TifaMod`，适配文件和模型位于原游戏目录。原 EXE、归档、存档及缓存不会被安装器改写。游戏运行时仍会正常自动保存。首次运行可能补编部分着色器。
- 露西亚加载后自动应用，支持主控和同伴。`Delete` 恢复原生外观，`Insert` 重新应用。手动存档前可先按 `Delete` 恢复原生外观，避免记入临时发型。蒂法运行时跳过冲突的 `protagonist-swap` 角色替换插件，文件原样保留。其他插件兼容性视插件版本而定。
- **建议搭配 DLSS 5 神经渲染使用。** 硬件支持时按 `F10`，DLSS 超分可试「超高画质」。发丝边缘有重影时可先关闭插帧对比。
- 本次更新针对安装和进度路径。已用测试存档、79 个占位归档及两个旧版安装器离线验证安装、迁移、卸载和启动参数。尚未进游戏实测。强光下发丝仍可能有碎点。

### 下载与源码

[含源码的安装包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.2-pc/GTA6-Tifa-VODKA.zip)　·　[SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.2-pc/GTA6-Tifa-VODKA.zip.sha256)　·　[AI 下载最新版 ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip)　·　[AI 读取最新版 JSON](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa.json)

自动化下载读取清单里的 `url`、`size_bytes` 和 `sha256`。修复补丁见 `patch`。ZIP 中的 `Source.zip` 含配套程序源码，GitHub 自动生成的 Source code 压缩包只含仓库文档。

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
