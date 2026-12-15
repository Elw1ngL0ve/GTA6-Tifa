# GTA6 Tifa | 蒂法经典战斗服 V31.3.1 · VODKA 0.7.5

在 GTA6 PC 版中，把露西亚替换为《最终幻想 VII》的蒂法。V31.3.1 采用**经典战斗服**，支持露西亚主控和同伴状态。适用于 Windows x64、游戏 1.0.2.1 和 VODKA 0.7.5。

[**下载 GTA6 Tifa V31.3.1 完整包 · 98.2 MiB**](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.1-pc/GTA6-Tifa-VODKA.zip)　·　[SHA-256 校验文件](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.1-pc/GTA6-Tifa-VODKA.zip.sha256)

[单独下载一键卸载工具 · 适用于 V31.3 / V31.3.1](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/download/v31.3.1-pc/GTA6-Tifa-Uninstall.exe)

### 给 AI 助手下载

[一键下载最新版完整包（ZIP）](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip)　·　[机器可读清单（JSON）](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa.json)　·　[最新 SHA-256](https://github.com/Elw1ngL0ve/GTA6-Tifa-VODKA/releases/latest/download/GTA6-Tifa-VODKA.zip.sha256)

自动化下载可先读取 JSON，使用其中的版本化直链 `url` 下载，校验 `size_bytes` 和 `sha256`。下载完成后无需自动运行安装器。

请下载上面的完整包。GitHub 自动生成的 Source code 压缩包只含仓库文档。

## 一键卸载

V31.3.1 增加卸载工具，角色模型和运行核心沿用 V31.3。已安装 V31.3 的玩家可以单独下载卸载工具，无需重装。

- 新安装的玩家请先退出游戏和独立版启动器，双击独立目录里的「卸载\一键卸载.exe」，核对路径并确认。
- 已安装 V31.3 时，在安装目录外运行 GTA6-Tifa-Uninstall.exe，选择 GTA6-Tifa-313 文件夹。也可以在新版安装器中点「一键卸载」。
- 工具只移除清单中核对通过的程序、模型及资源链接。存档、缓存、设置、额外文件与无法核对的文件保留在同级 GTA6-Tifa-313-保留-日期时间-编号 目录。重装不会自动导入旧存档。

## 推荐画面设置

**建议搭配 DLSS 5 神经渲染使用。** 硬件和驱动支持时，在普通版启动器的「系统 → 获取运行库」中安装与显卡匹配的 DLSS 超分与 Neural Rendering 组件，完成校验后再安装本 MOD。神经渲染是可选实验功能，实际可用性以启动器检测为准。

进入游戏后按 `F10`，打开画面设置。以 2560 × 1440 为例，DLSS 超分可选「超高画质」，开启 `Neural Rendering (DLSS 5)`，神经渲染分辨率先试 75%。如果跑动时发丝或手脚周围有重影，先关闭 `Frame generation`（插帧）再对比。神经渲染和插帧可以分开设置。

## 经典战斗服版

- 4K 底色、2K 法线和高光贴图。发梢随转身和停步摆动，调整了耳后和肩背的细发。
- 眼神、眨眼、眉颊和口型跟随露西亚的面部动作，效果取决于游戏提供的骨骼信号。
- 露西亚加载后自动应用。按 `Delete` 请求恢复原生外观，按 `Insert` 重新应用蒂法。

## 安装

1. 准备 Windows 10 或 11 x64、支持 x86-64-v3 的处理器、.NET Framework 4.8、WebView2、匹配的游戏文件及 [VODKA 0.7.5 Windows 便携版](https://github.com/skuza-oss/vodka/releases/tag/v0.7.5)。普通版启动器需先校验 SDL3 3.4.20 和 D3D12 Agility SDK 1.620.2。安装包不含游戏本体、预生成的游戏镜像或原版启动器。
2. 正常退出游戏和启动器，等着色器任务结束。把完整包解压到较短的本地路径，双击 `TifaSetup.exe`。保留 Files 目录，`Source.zip` 是配套源码，无需解压即可安装。
3. 选择原版 vodka-launcher.exe、游戏目录中的 `game_scarlett_master.exe` 和安装位置。选择与游戏同盘的 NTFS 上级文件夹，放在原版游戏、启动器和解压目录之外。建议预留 3 GB 以上空间，存档与着色器缓存另计。
4. 点击「仅检查」，通过后点击「开始安装」。之后从新建的 `GTA6-Tifa-313\vodka-launcher.exe` 启动。保留原路径和恢复模块。首次使用有独立的存档与缓存，按启动器提示准备着色器。

**已有旧版请另装新目录。** 安装器不会迁移旧进度。新版默认 Series S、1920 × 1080、60 FPS 上限，超分与插帧默认关闭。可在独立启动器中自行调整。

## 存档与回退

建议先备份进度。手动存档前在自由行动时按 `Delete`，确认露西亚原生头发和服装恢复后再另存新槽。自动存档可能记录临时发型。正常退出后可从原入口切回。独立版的大型归档通过 NTFS 硬链接与原版共用，请勿修改或覆盖 .rpf 和 .ttpf 文件。

## 验证范围与已知问题

VODKA 0.7.5 配套版已通过 25 项模型接口测试，已用 79 个占位归档验证独立安装、旧目录保护、游戏启动和三种着色器准备模式的参数，尚未在游戏中实测。此前 0.7.3 环境下已实际加载 V31.3 模型。强光下发丝边缘仍可能有碎点，快速转身可能轻微穿模。长时间待机后进入过场的显示稳定性仍待验证。

## 文件校验

SHA-256　`c816bdb6e2c5eed45c63c2d64f65ee8cf04717e93def44839ed0fe690dc72ba8`

## 署名与许可

经典战斗服模型基于 A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)。Tifa Lockhart 与 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。本项目为非官方同人作品。素材再分发许可尚未确认，请勿据此推定已获授权。

基于 [VODKA](https://github.com/skuza-oss/vodka)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod/releases/tag/alpha-2.2) 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供。各上游组件保留各自许可，详见包内「来源与许可.txt」、Licenses 和 `Source.zip`。程序许可不涵盖模型及美术素材。

**模型及美术素材禁止商用**
