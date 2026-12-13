# GTA6 PC 版 MOD｜蒂法 Tifa Lockhart V28.5

在 PC 上通过 **VODKA 0.7.0** 运行《GTA6》时，用《最终幻想 VII》的蒂法替换露西亚。无论你操控露西亚，还是她以同伴身份出现，都可以使用这套模型。适配游戏版本 **1.0.2.1**。

[**下载 V28.5 完整包 · 185.6 MiB**](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28.5-pc/Tifa-V28.5-GTA6-PC-VODKA-0.7.0.zip)　·　[SHA-256 校验文件](https://github.com/Elw1ngL0ve/Tifa-V28-VODKA/releases/download/v28.5-pc/Tifa-V28.5-GTA6-PC-VODKA-0.7.0.zip.sha256)

**已装 V28 或 V28.1 的玩家**　请保留旧版，解压完整包后另选一个上级目录安装。新版要在本机重新生成角色模块对应的游戏适配文件，直接覆盖旧目录会导致校验失败。新旧入口各自保存进度和缓存，安装器不会迁移存档。

## V28.5 更新

**背面的长发更细了。** 第三人称视角下，能看到肩背两侧、后脑和红色发带下方新添的细丝。以经典装高清模型为例，背面的散丝从开发版 V28.3 的 77 缕增加到 183 缕。发梢逐渐收细，发根保留成束的厚度。

**头发的光泽更柔和。** 压低了背部长发上从头顶贯穿到发带的亮纹，减弱细小凹凸，让外层发丝和内层长发的高光过渡更连贯。经典造型和 Shining Spirit 各用一组 4K 底色、2K 法线与 2K 高光贴图。

**转身和停步时，发束逐渐回落。** 长发按四段计算惯性，盘发两侧的鬓发分别摆动。新版限制了单帧位移，并减轻肩背碰撞对发梢的推力。快速转身或抬肩仍可能轻微穿模。

**表情跟随露西亚。** 新增嘴部开合、眼睑和视线驱动。读取不到嘴部动作时保持中性，缺少眼睑信号时自动眨眼。实际对话中的同步程度取决于游戏提供的骨骼数据。

**移除每五秒一次的诊断。** 新版取消了定时遍历模型和材质的任务，保留角色与骨架检查，并继承 V28.1 的模型加载修复。

## 服装与操作

13 套服装，默认经典装。按一次 `PageUp` 可以从经典装切到 Shining Spirit。鞋型随当前穿戴状态匹配。

| 按键 | 功能 |
| --- | --- |
| `PageUp` / `PageDown` | 上一套 / 下一套，首尾循环 |
| `Delete` | 请求恢复原生露西亚 |
| `Insert` | 重新应用蒂法 |

## 安装

1. 准备 Windows 10 / 11 x64、支持 x86-64-v3 的处理器、.NET Framework 4.8、WebView2、匹配的游戏文件和 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)。先在普通版启动器的运行库页校验 SDL3 3.4.20 和 D3D12 Agility SDK 1.620.2。
2. 正常退出游戏和启动器，等着色器任务结束。完整解压下载的 ZIP，打开 `TifaSetup.exe`。
3. 分别选择原版启动器、游戏目录和安装位置。安装位置要和游戏在同一块 NTFS 分区，放在游戏、启动器和解压目录之外。至少留出 2 GB 空间，缓存和存档另计。
4. 点“仅检查”，通过后点“开始安装”。以后从新建的 `TifaV28\vodka-launcher.exe` 进入。首次使用需要单独准备着色器，进度和缓存独立保存。

**存档与回退**　建议先备份进度。手动存档前按 `Delete`，确认露西亚原生头发和服装恢复后再另存新槽。自动存档可能记录临时发型。正常退出后可从原入口切回。大型归档使用 NTFS 硬链接，请勿修改或覆盖独立目录里的 `.rpf` 和 `.ttpf`。

## 验证范围

已验证完整包解压、安装、自检和四种启动参数。试装用占位归档检查文件大小、硬链接和只读锁定。24 项缓冲区接口、12 项角色与换装、6 项头发运动测试通过。63 份模型完成 126 次模拟表情变形与复原。

以上均为离线测试。游戏内的动态光泽、实际对话、帧时间和存读档仍待验证。

## 文件校验

```text
6a6b16d042987011dd0fec85121a59a6911b41d4224ec0ee68c1a93b33928b4d  Tifa-V28.5-GTA6-PC-VODKA-0.7.0.zip
```

## 模型来源

- 经典装及衍生适配 · A$AP BERG 的 [FFVII REMAKE Tifa Rig v1](https://asapberg.gumroad.com/l/nddxbs)
- Shining Spirit · Kanbara914 的 [FFVII Rebirth – Tifa (Shining Spirit) XPS](https://www.deviantart.com/kanbara914/art/FFVII-Rebirth---Tifa-%28Shining-Spirit%29_XPS-1152469557)

Tifa Lockhart 和 FINAL FANTASY VII 相关角色及美术归 SQUARE ENIX 等权利人所有。感谢两位模型作者。本项目为非官方同人作品，与原作者及游戏厂商无隶属关系。素材再分发许可尚未确认，请勿据此推定已获授权。

## 程序与许可

基于 [VODKA 0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0)、[VIper](https://gitlab.com/viper-mods-group/viper) 和 Protagonist Swap Mod 的露西亚服装恢复逻辑。安装器、启动适配器及本地程序改动按 GPL-3.0-or-later 提供，各上游组件沿用各自许可。详见完整包内 `来源与许可.txt`、`Licenses` 和 `Source.zip`。程序许可不涵盖模型和美术素材。

**模型及美术素材禁止商用**
