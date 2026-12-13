# 蒂法 V28 · 自动选鞋版

适用于 **VODKA 0.7.0** 和游戏 **1.0.2.1** 的非官方角色替换 MOD。只替换露西亚，支持主控和同伴两种状态。默认穿经典装，按一次 `PageUp` 就能切到 Shining Spirit。

**[下载 V28 完整安装包（169 MiB）](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28/Tifa-V28-Auto-VODKA-0.7.0.zip)** · [发布页与校验文件](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/tag/v28)

请选择 `Tifa-V28-Auto-VODKA-0.7.0.zip`。GitHub 自动生成的 Source code 压缩包仅含仓库文档。MOD 对应的程序源码和构建说明在安装包内的 `Source.zip`。

## 换装和自动选鞋

| 按键 | 功能 |
| --- | --- |
| `PageUp` / `PageDown` | 上一套 / 下一套，13 套循环切换 |
| `Delete` | 请求恢复原生露西亚 |
| `Insert` | 重新应用蒂法 |

鞋型跟随露西亚的穿戴状态自动切换，无需手动按键。普通鞋或只穿袜子时保留服装配鞋，识别到拖鞋或人字拖时换成拖鞋，持续确认没有鞋袜后才切成赤足。剧情只改变动作、未更新穿戴记录时，鞋型可能保持不变。

## 安装

1. 准备 Windows 10 / 11 x64、支持 x86-64-v3 的处理器、.NET Framework 4.8、WebView2、匹配的游戏文件和 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)。先在普通版启动器的运行库页校验 SDL3 3.4.20 和 D3D12 Agility SDK 1.620.2。
2. 正常退出游戏和启动器，等着色器任务结束。完整解压下载的 ZIP，打开 `TifaSetup.exe`。
3. 分别选择原版启动器、游戏目录和安装位置。安装位置要和游戏在同一块 NTFS 分区，放在游戏、启动器和解压目录之外。至少留出 2 GB 空间，缓存和存档另计。
4. 点“仅检查”，通过后点“开始安装”。以后从新建的 `TifaV28\vodka-launcher.exe` 进入。首次使用需要单独准备着色器，进度和缓存独立保存。

**存档与回退**　建议先备份进度。手动存档前按 `Delete`，确认露西亚原生头发和服装恢复后再另存新槽。自动存档可能记录临时发型。正常退出后可从原入口切回。大型归档使用 NTFS 硬链接，请勿修改或覆盖独立目录里的 `.rpf` 和 `.ttpf`。

## 验证范围

已通过离线安装、文件校验、启动参数检查和 12 项模拟测试。实机任务、同伴表现、按键和存读档仍待验证。头发碰撞只覆盖部分身体区域，特殊姿势下可能穿模。

用 PowerShell 在下载目录运行 `Get-FileHash .\Tifa-V28-Auto-VODKA-0.7.0.zip -Algorithm SHA256`，结果应与发布页的 `.sha256` 文件一致。

```text
86feec69ef539dc4ee25f827f765a066c104981c730afee2da5290c3d2eff5de
```

包内说明文件已改名为 `readme.txt`。内部清单仍使用旧名 `先读我.txt`，两者内容校验值相同。

## 模型来源

- 经典装及衍生适配 · A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)
- Shining Spirit · Kanbara914 的 [FFVII Rebirth – Tifa (Shining Spirit) XPS](https://www.deviantart.com/kanbara914/art/FFVII-Rebirth---Tifa-%28Shining-Spirit%29_XPS-1152469557)

Tifa Lockhart 和 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。感谢两位模型作者。本项目为非官方同人作品，与原作者及游戏厂商无隶属关系。素材再分发许可尚未确认，请勿据此推定已获授权。

## 程序与许可

基于 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 Protagonist Swap Mod 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供，各上游组件沿用各自许可。详见包内 `来源与许可.txt`、`Licenses` 和 `Source.zip`。程序许可不涵盖模型和美术素材。

**模型及美术素材禁止商用**
