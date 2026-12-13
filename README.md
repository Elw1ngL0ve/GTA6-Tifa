# GTA6 PC 版 MOD｜蒂法 Tifa Lockhart V28.1

在 PC 上通过 **VODKA 0.7.0** 运行《GTA6》时，用《最终幻想 VII》的蒂法替换露西亚。无论你操控露西亚，还是她以同伴身份出现，都可以使用这套模型。适配游戏版本 **1.0.2.1**。

[下载 V28.1 更新包或完整包](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/tag/v28.1-pc)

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

## V28.1 更新

如果你进入游戏后仍看到露西亚，按 `Insert` 也没有变化，请查看独立目录下的 `logs/launcher.log`。V28 旧版遇到以下两条连续报错时，会在加载模型前中止替换。

```text
TIFA_REFRESH_V1 result=Err("invalid mode")
TIFA PRIVATE handshake refused
```

旧运行时把模型专用的缓冲区请求交给了普通刷新接口。V28.1 补上专用请求的处理和上传确认，并同步更新启动适配器的校验清单。反复按键或清除着色器缓存无法解决这类报错。

| 使用情况 | 选择一个下载 |
| --- | --- |
| 已装 GitHub 的 V28 独立版 | [Tifa-V28.1-GTA6-PC-Update.zip（22.9 MiB）](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28.1-pc/Tifa-V28.1-GTA6-PC-Update.zip) |
| 首次安装，或只有旧的安装压缩包 | [Tifa-V28.1-GTA6-PC-VODKA-0.7.0.zip（179.2 MiB）](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28.1-pc/Tifa-V28.1-GTA6-PC-VODKA-0.7.0.zip) |

**从 V28 更新**　正常退出游戏和启动器，等着色器任务结束。把原有的 `TifaBridge.exe` 和 `native28/vodka.exe` 备份到安装目录外，再把更新包中 `Files` 里面的两个文件按相同路径复制到 `TifaV28`。运行 `离线自检.cmd`，通过后照常启动。回退时恢复同一对文件。请勿覆盖普通版 VODKA 或其他定制版。

**首次安装**　解压完整包，打开 `TifaSetup.exe`，按 [安装说明](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA#安装) 操作。补丁不含模型，程序对应源码在两个下载包内的 `Source.zip`。

## 验证范围

已通过 24 项离线接口测试和 12 项角色及换装测试。安装器能识别混用的新旧文件。模拟测试无法确认最终游戏画面，V28.1 仍待验证主控和同伴的实际显示、换装、头发摆动及存读档。局部碰撞不能覆盖所有动作。

<details>
<summary>SHA-256 校验</summary>

```text
3316607de270f10c3fe365b74c155f5fa09b50ad500a80430beaf61339f5ebda  Tifa-V28.1-GTA6-PC-Update.zip
7cba1c27c2adc40a2dc719007ab24c5f5d352809ebcf8c5bf32d370defe443d5  Tifa-V28.1-GTA6-PC-VODKA-0.7.0.zip
```

</details>

## 模型来源

- 经典装及衍生适配 · A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)
- Shining Spirit · Kanbara914 的 [FFVII Rebirth – Tifa (Shining Spirit) XPS](https://www.deviantart.com/kanbara914/art/FFVII-Rebirth---Tifa-%28Shining-Spirit%29_XPS-1152469557)

Tifa Lockhart 和 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。感谢两位模型作者。本项目为非官方同人作品，与原作者及游戏厂商无隶属关系。素材再分发许可尚未确认，请勿据此推定已获授权。

## 程序与许可

基于 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 Protagonist Swap Mod 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供，各上游组件沿用各自许可。详见完整包内 `来源与许可.txt`、`Licenses` 和 `Source.zip`。程序许可不涵盖模型和美术素材。

**模型及美术素材禁止商用**
