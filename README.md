# GTA6 PC 版 MOD｜蒂法 Tifa Lockhart V28

在 PC 上通过 **VODKA 0.7.0** 运行《GTA6》时，用《最终幻想 VII》的蒂法替换露西亚。无论你操控露西亚，还是她以同伴身份出现，都可以使用这套模型。适配游戏版本 **1.0.2.1**。

**[下载蒂法 V28 完整安装包（169 MiB）](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28-pc/Tifa-V28-GTA6-PC-VODKA-0.7.0.zip)** · [GitHub Release](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/tag/v28-pc)

## 头发物理与角色材质

**长发随动作摆动**  
经典造型的长发分成四段计算惯性。起跑时发梢向后扬，转身时顺着转向摆动，停步后逐渐回落。程序会根据背部和衣服表面的位置调整发束，减少长发穿进衣服的情况。

**Shining Spirit 单独处理了发型**  
盘发保持固定，脸颊两侧的发束可以分别摆动。抬起一侧肩膀时，只有碰到肩膀的那一侧发束会被推开。

**两套独立材质**  
经典系列和 Shining Spirit 各有一套 4K 颜色贴图、2K 法线贴图和 2K 高光贴图。颜色贴图保留服装纹理，法线和高光贴图分别控制表面的凹凸细节和反光表现。

**骨骼与换装**  
高精度模型绑定了 53 根骨骼，包含手指关节，让手部能跟随游戏动作弯曲。共 13 套服装，默认穿经典装，按一次 `PageUp` 就能切到 Shining Spirit。鞋型随露西亚的穿戴状态自动匹配。

## 操作

| 按键 | 功能 |
| --- | --- |
| `PageUp` / `PageDown` | 循环切换上一套 / 下一套服装 |
| `Delete` | 请求恢复原生露西亚 |
| `Insert` | 重新应用蒂法 |

## 安装

1. 准备 Windows 10 / 11 x64、支持 x86-64-v3 的处理器、.NET Framework 4.8、WebView2、匹配的游戏文件和 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)。先在普通版启动器的运行库页校验 SDL3 3.4.20 和 D3D12 Agility SDK 1.620.2。
2. 正常退出游戏和启动器，等着色器任务结束。完整解压下载的 ZIP，打开 `TifaSetup.exe`。
3. 分别选择原版启动器、游戏目录和安装位置。安装位置要和游戏在同一块 NTFS 分区，放在游戏、启动器和解压目录之外。至少留出 2 GB 空间，缓存和存档另计。
4. 点“仅检查”，通过后点“开始安装”。以后从新建的 `TifaV28\vodka-launcher.exe` 进入。首次使用需要单独准备着色器，进度和缓存独立保存。

**存档与回退**　建议先备份进度。手动存档前按 `Delete`，确认露西亚原生头发和服装恢复后再另存新槽。自动存档可能记录临时发型。正常退出后可从原入口切回。大型归档使用 NTFS 硬链接，请勿修改或覆盖独立目录里的 `.rpf` 和 `.ttpf`。

## 测试与已知限制

已完成离线安装、文件校验、骨骼绑定和发束运动模拟测试。头发只对局部身体和衣物做碰撞处理，特殊姿势下仍可能穿模。剧情任务、同伴表现和存读档尚未完成实机验证。

请下载 `Tifa-V28-GTA6-PC-VODKA-0.7.0.zip`。MOD 对应的程序源码和构建说明位于包内的 `Source.zip`。GitHub 自动生成的 Source code 压缩包仅含仓库文档。

<details>
<summary>下载校验</summary>

[下载 SHA-256 校验文件](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28-pc/Tifa-V28-GTA6-PC-VODKA-0.7.0.zip.sha256)，或用 PowerShell 运行 `Get-FileHash .\Tifa-V28-GTA6-PC-VODKA-0.7.0.zip -Algorithm SHA256` 对照下方结果。

```text
86feec69ef539dc4ee25f827f765a066c104981c730afee2da5290c3d2eff5de
```

包内 `readme.txt` 在内部清单里仍用旧名 `先读我.txt`，两者内容校验值相同。

</details>

## 模型来源

- 经典装及衍生适配 · A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)
- Shining Spirit · Kanbara914 的 [FFVII Rebirth – Tifa (Shining Spirit) XPS](https://www.deviantart.com/kanbara914/art/FFVII-Rebirth---Tifa-%28Shining-Spirit%29_XPS-1152469557)

Tifa Lockhart 和 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。感谢两位模型作者。本项目为非官方同人作品，与原作者及游戏厂商无隶属关系。素材再分发许可尚未确认，请勿据此推定已获授权。

## 程序与许可

基于 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 Protagonist Swap Mod 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供，各上游组件沿用各自许可。详见包内 `来源与许可.txt`、`Licenses` 和 `Source.zip`。程序许可不涵盖模型和美术素材。

**模型及美术素材禁止商用**
