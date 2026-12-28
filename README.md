# AE2 NEI AutoCraft Bridge

[![Latest Release](https://img.shields.io/github/v/release/peco331/ae2-nei-autocraft-bridge?label=Release&color=2f81f7)](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

在 AE2 合成终端里使用 GTNH NEI 的书签合成链，原料直接从 ME 网络提取。在工作台上如何使用 NEI 书签合成链，在 ME 合成终端里便如何使用：`Shift+C` 按书签数量合成，`Shift+Ctrl+C` 只补缺失。中间材料会先完成合成，成品进入背包。

[下载](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) · [更新日志](CHANGELOG.md) · [开发说明](DEVELOPMENT.md) · [English](#english)

## 安装

1. 从 [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) 下载最新的 `ae2-nei-autocraft-bridge-<版本>.jar`。
2. 退出游戏与服务端，将 JAR 放入 `mods/` 目录并移除旧版本。
   - **单人**：放入客户端 `mods/`。
   - **多人**：客户端与服务端均需安装，且**版本必须一致**，否则无法进服。
3. 无需替换 AE2、NEI 或 NEE 的 JAR。

## 使用

1. 在 NEI 配方界面点击心形，收藏目标物品及中间材料的**工作台配方**。
2. 在目标配方的心形上按 `Shift+A` 将整条合成链加入书签；按住 `Ctrl` 滚动滚轮调整目标数量。
3. 打开 **ME 合成终端**，将鼠标指向书签组左侧的括号：

| 快捷键 | 效果 |
| --- | --- |
| `Shift+C` | 合成物品：按书签数量合成一批，成品进入背包 |
| `Shift+Ctrl+C` | 合成缺失物品：先从 ME 取出已有成品到背包，只合成不足的部分 |

例：目标为 4 个涡轮且 ME 中已有 2 个，按 `Shift+Ctrl+C` 会先取出 2 个、再合成 2 个，背包得到 4 个。

- 指向组内某个产物而非括号时，只执行通向该产物的步骤。
- 需在 NEI 设置中开启「自动合成」；合成期间保持终端开启。
- 多余的中间材料与合成格余料会尽量存回 ME，ME 拒收时留在背包。
- 快捷键以 NEI 实际键位设置为准。

## 注意

- **只执行工作台（2×2 / 3×3）配方。** 机器配方可以收藏，但对应材料需先由机器制成；合成链停在机器配方时，聊天栏会提示缺失材料。
- 不调用 AE2 合成 CPU 或样板。
- ME 网络需通电，玩家需具备提取权限（存回余料需注入权限）；背包需留空位接收成品。
- 断电、关闭终端或背包已满时会中途停止，已完成的步骤不会回滚。
- 超大 ME 网络与无线终端，以及含耐久工具或矿辞替代较多的配方链尚未充分测试，遇到问题欢迎反馈。

## 兼容性

| 组件 | 已验证版本 |
| --- | --- |
| GTNH | `2.9.0-RC-1`、`2.9.0`、`2.9.2`（Minecraft 1.7.10 / Forge 1614） |
| AE2 | `rv3-beta-1078-GTNH`、`rv3-beta-1082-GTNH`、`rv3-beta-1095-GTNH`、`rv3-beta-1104-GTNH` |
| NEI | `2.8.145-GTNH`、`2.8.159-GTNH`、`2.8.171-GTNH`、`2.8.176-GTNH` |
| NotEnoughEnergistics | `1.7.45`、`1.7.50`、`1.8.0` |

游戏内实测覆盖 GTNH 2.9.0-RC-1、2.9.0 与 2.9.2；AE2 `rv3-beta-1082-GTNH`、NEI `2.8.159-GTNH` 与 GTNH 2.9.1 已完成钩子兼容检查。其他 AE2 / NEI 分支或版本未必兼容。各版本改动见 [CHANGELOG.md](CHANGELOG.md)。

## 反馈问题

在 [Issues](https://github.com/peco331/ae2-nei-autocraft-bridge/issues) 提交问题时请附带：

- 整合包版本，以及 AE2 / NEI / NEE / 本模组版本；
- 目标配方与数量、按下的快捷键以及实际结果；
- 合成前后背包、ME 与合成格中相关物品的数量变化；
- 日志中含 `[AE2-NEI-Bridge]` 的片段（排查时可加 JVM 参数 `-Dae2nei.debug=true` 输出详细日志）。

## 许可证

以 [MIT](LICENSE) 许可发布，第三方声明见 [THIRD_PARTY.md](THIRD_PARTY.md)。本项目为非官方附加模组，与 GTNH、AE2 官方无关。构建说明见 [DEVELOPMENT.md](DEVELOPMENT.md)。

---

## English

Use GTNH NEI autocrafting chains (`Shift+C` Craft Items / `Shift+Ctrl+C` Craft Missing Items) in AE2 Crafting Terminals, pulling ingredients directly from the ME network.

- **Install**: Download `ae2-nei-autocraft-bridge-<version>.jar` from [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest). Multiplayer requires the exact same version on both client and server.
- **Scope**: Workbench (2×2 / 3×3) recipes only; does not use AE2 Crafting CPUs or patterns.
- **Compatibility**: Verified in-game on GTNH `2.9.0-RC-1`, `2.9.0` and `2.9.2` (Minecraft 1.7.10 / Forge 1614); hook-checked on GTNH `2.9.1`.
- **License**: [MIT](LICENSE).
