# GTA6 Tifa VODKA | 蒂法经典战斗服 V31.5

把 GTA6 PC 版的露西亚替换成蒂法。**从原来的 VODKA 启动，继续原来的进度。** 支持 Windows x64、游戏 1.0.2.1 和 VODKA 0.7.5。

[**下载一键安装 / 更新工具**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-Setup.exe)

退出游戏和启动器，双击下载的 EXE，点 **一键安装 / 更新**。完成后仍从原来的 VODKA 启动。以后再打开同一个工具、点同一个按钮，就能检查新版。

- **第一次安装**　工具查找常用目录里的启动器和已下载的资源。找不到或无法确定目标时，选择平时能读到进度的 `vodka-launcher.exe`。缺少资源时自动下载约 98 MiB 的 V31.3.1 资源包并校验，无需运行旧安装器。
- **已装 V31.3.2**　自动核对并原位更新，复用模型，保留进度、缓存和设置。已装 V31.5 会核对组件，无需重复安装。
- **旧独立版 V31.3 / V31.3.1**　确认迁移后移除旧入口，旧进度保存在同级 `GTA6-Tifa-313-保留-…` 文件夹中，不会合并存档。若未自动找到旧目录，将工具放在 `GTA6-Tifa-313` 旁边再打开。

工具通过 GitHub 检查正式版，对新安装器核对 SHA-256 后继续操作。Windows 可能提示确认。请保留原启动器，遇到未知版本或组件被改动时先核实文件。

### V31.5 手臂修正

调整两侧肩头到袖口的骨骼权重，改善垂手时上臂外鼓和袖口折弯。保留原有右肘修正。三档模型已做离线检查，实际动作效果仍待确认。

### 卸载

退出游戏和启动器，打开安装器点「卸载」，选择安装时使用的启动器。工具切回原核心，按清单移除蒂法文件，保留进度、缓存、玩家调整的设置和其他 MOD。单独下载的卸载工具也支持旧独立版。

### 使用说明

- 需要已正常使用过的 [VODKA 0.7.5](https://github.com/skuza-oss/vodka/releases/tag/v0.7.5)、SDL3 3.4.20、D3D12 Agility SDK 1.620.2、.NET Framework 4.8 和支持 x86-64-v3 的处理器。启用原生模组。游戏和核心目录需要可写。
- 仅切换启动器配置中的 `paths.larpExe`。配套核心位于原核心旁的 `TifaMod`，适配文件和模型位于原游戏目录。原 EXE、归档、存档及缓存不会被安装器改写。游戏运行时仍会正常自动保存。首次运行可能补编部分着色器。
- 露西亚加载后自动应用，支持主控和同伴。`Delete` 恢复原生外观，`Insert` 重新应用。手动存档前可先按 `Delete` 恢复原生外观，避免记入临时发型。蒂法运行时跳过冲突的 `protagonist-swap` 角色替换插件，文件原样保留。其他插件兼容性视插件版本而定。
- **建议搭配 DLSS 5 神经渲染使用。** 硬件支持时按 `F10`，DLSS 超分可试「超高画质」。发丝边缘有重影时可先关闭插帧对比。

### 下载与源码

[含源码的安装包](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.5-pc/GTA6-Tifa-VODKA.zip)　·　[SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.5-pc/GTA6-Tifa-VODKA.zip.sha256)　·　[AI 下载最新版 ZIP](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip)　·　[AI 读取最新版 JSON](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa.json)

自动化下载读取清单里的 `url`、`size_bytes` 和 `sha256`。安装和更新使用同一份程序。ZIP 中的 `Source.zip` 含配套程序源码，GitHub 自动生成的 Source code 压缩包只含仓库文档。

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
