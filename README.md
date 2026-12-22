[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

# In Falsus 全曲显示补丁

适用于 Steam 版 **In Falsus 1.5.0b · Windows x64 · Steam Build 27494335**。无需先通关剧情，即可在选曲页查看受剧情进度限制的歌曲，选择已有谱面的难度。v3 同时修正了游玩时的占位曲绘和难度问号，以及结算页的难度数字。

[直接下载 GameAssembly.dll](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/download/v3/GameAssembly.dll) · [v3 发布说明](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/tag/v3) · [查看更新日志](CHANGELOG.md)

> **升级后启动闪退？** 1.5.0b 与旧补丁不兼容。请先在 Steam 中验证游戏文件完整性，恢复当前版本的原版 DLL，再核对下方哈希并安装 v3。仍在使用 1.5.0 的玩家请下载 [v2](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/tag/v2)。

## 安装与升级

1. 完全退出游戏。在 Steam 库中右键 **In Falsus**，选择 **管理 → 浏览本地文件**。打开后应能看到 `infalsus.exe` 和 `GameAssembly.dll`。
2. 把原版 `GameAssembly.dll` 备份到游戏目录之外。请使用 1.5.0b 的原版文件，避免将旧补丁当作备份。
3. 从 [v3 Release](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/tag/v3) 的 **Assets** 下载 `GameAssembly.dll`。可选的 `GameAssembly.dll.sha256` 用于校验文件。
4. 将下载的 `GameAssembly.dll` 复制到 `infalsus.exe` 所在目录，选择**替换目标中的文件**。无需改名。
5. 从 Steam 启动游戏，进入选曲页。可以选一首之前因剧情进度而锁定的歌曲，检查游玩和结算时的曲绘与难度数字。

## 补丁范围

- 选曲列表、大小曲卡和难度按钮使用一致的显示规则。
- 保留 DLC 归属检查和谱面可用性检查。没有对应谱面的难度不会凭空出现。
- 补丁不会向存档写入全曲解锁标记。正常游玩仍可能保存成绩和进度。
- 探潜记录的挑战、干扰程度、通关状态和结算奖励沿用游戏本身的规则。

## 版本与校验

v3 仅适用于 1.5.0b（Build 27494335）。游戏更新后请先恢复对应版本的原版文件。如果原版哈希与下表不同，请勿套用这个 DLL。

| 文件 | SHA-256 |
| --- | --- |
| 1.5.0b 原版 `GameAssembly.dll` | `972e0bb6a121b1719f759bbc19741efe84026e81eeb108efc13c09b67e347b7a` |
| v3 补丁 `GameAssembly.dll` | `2e4534aa7a965bc69e1eb9f9636e219e032c8ddfb80d37c13c5e391b0867c6b1` |

原版和补丁文件同名。替换前，分别在游戏目录和下载目录中打开 PowerShell，运行以下命令，对照上表检查各自的哈希值。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GameAssembly.dll
```

## 卸载与排查

退出游戏，将备份的原版文件恢复为 `GameAssembly.dll`。如果游戏已经更新或没有备份，可在 Steam 的 **属性 → 已安装文件 → 验证游戏文件的完整性** 中恢复当前版本的文件。此操作也可能覆盖其他修改过的游戏文件。

如果遇到问题，请在 [Issues](https://github.com/Orion9919/In_Falsus_Show_All_Songs/issues) 中注明游戏版本、模式、曲目、难度、出现问题的界面及其他已安装的模组。请勿上传个人存档或账号信息。

这是非官方社区补丁，与游戏开发商及发行商无关联。
