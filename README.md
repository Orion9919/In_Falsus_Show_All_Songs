# In Falsus 全曲显示补丁

适用于 Steam 版 **In Falsus 1.5.0 · Windows x64**。无需先通关剧情，即可在选曲页查看受剧情进度限制的歌曲，选择已有谱面的难度。v2 同时修正了游玩时的占位曲绘和难度问号，以及结算页的难度数字。

[下载 v2 补丁](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/tag/v2) · [查看更新日志](CHANGELOG.md)

## 安装与升级

1. 完全退出游戏。在 Steam 库中右键 **In Falsus**，选择 **管理 → 浏览本地文件**。打开后应能看到 `infalsus.exe` 和 `GameAssembly.dll`。
2. 把原版 `GameAssembly.dll` 备份到游戏目录之外。从 v1 升级时，请保留之前的原版备份。
3. 从 [v2 Release](https://github.com/Orion9919/In_Falsus_Show_All_Songs/releases/tag/v2) 的 **Assets** 下载 `GameAssembly_ShowAll_v2.dll`。GitHub 自动生成的源码压缩包只包含文档。
4. 将下载的文件复制到游戏根目录，把现有 DLL 改名留存，再将新文件重命名为 `GameAssembly.dll`。请先在资源管理器中开启文件扩展名显示，避免多出一个 `.dll`。
5. 从 Steam 启动游戏，进入选曲页。可以选一首之前因剧情进度而锁定的歌曲，检查游玩和结算时的曲绘与难度数字。

## 补丁范围

- 选曲列表、大小曲卡和难度按钮使用一致的显示规则。
- 保留 DLC 归属检查和谱面可用性检查。没有对应谱面的难度不会凭空出现。
- 补丁不会向存档写入全曲解锁标记。正常游玩仍可能保存成绩和进度。
- 探潜记录的挑战、干扰程度、通关状态和结算奖励沿用游戏本身的规则。

## 版本与校验

本补丁针对 1.5.0 的特定构建制作。游戏更新后请先恢复对应版本的原版文件。如果原版哈希与下表不同，请勿套用这个 DLL。

| 文件 | SHA-256 |
| --- | --- |
| 1.5.0 原版 `GameAssembly.dll` | `36db4bed0b69d17ca230683d76899a363a70e7675abf4b1c5a61e555d2d38dfc` |
| v2 补丁 `GameAssembly_ShowAll_v2.dll` | `1432031f07e1bca2ce87ae69114d59a56ce6a22e3d07943bc044071b4ca947de` |

在文件所在目录打开 PowerShell，按需运行以下命令。输出中的大小写不影响比对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GameAssembly.dll
Get-FileHash -Algorithm SHA256 -LiteralPath .\GameAssembly_ShowAll_v2.dll
```

## 卸载与排查

退出游戏，将备份的原版文件恢复为 `GameAssembly.dll`。如果游戏已经更新或没有备份，可在 Steam 的 **属性 → 已安装文件 → 验证游戏文件的完整性** 中恢复当前版本的文件。此操作也可能覆盖其他修改过的游戏文件。

如果遇到问题，请在 [Issues](https://github.com/Orion9919/In_Falsus_Show_All_Songs/issues) 中注明游戏版本、模式、曲目、难度、出现问题的界面及其他已安装的模组。请勿上传个人存档或账号信息。

这是非官方社区补丁，与游戏开发商及发行商无关联。
