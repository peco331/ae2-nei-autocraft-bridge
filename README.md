# AE2 NEI AutoCraft Bridge

[![Latest Release](https://img.shields.io/github/v/release/peco331/ae2-nei-autocraft-bridge?label=Release&color=2f81f7)](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

在 AE2 合成终端里使用 GTNH NEI 书签合成链，原料直接从 ME 网络提取。`Shift+C` 按书签数量合成，`Shift+Ctrl+C` 只补缺失，成品进入背包。

[下载](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) · [更新日志](CHANGELOG.md) · [开发说明](DEVELOPMENT.md) · [English](#english)

## 安装

从 [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) 下载 `ae2-nei-autocraft-bridge-<版本>.jar` 放入 `mods/` 目录。单人仅放客户端；多人需客户端与服务端安装相同版本。

## 使用

在 NEI 中开启「自动合成」并建立工作台配方书签链后，打开 **ME 合成终端**，将鼠标指向书签组左侧括号：

| 快捷键 | 效果 |
| --- | --- |
| `Shift+C` | 合成物品：按书签数量合成一批，成品进入背包 |
| `Shift+Ctrl+C` | 合成缺失物品：先从 ME 取出已有成品，只合成不足的部分 |

例：目标为 4 个涡轮且 ME 中已有 2 个，按 `Shift+Ctrl+C` 会先取出 2 个、再合成 2 个，背包得到 4 个。

- 指向组内某个产物而非括号时，只执行通向该产物的步骤。
- 多余的中间材料与合成格余料会尽量存回 ME，存不下时留在背包。

## 注意

- **只执行 2×2 / 3×3 工作台配方**，不调用 AE2 合成 CPU 或样板；合成链遇到机器配方时会在聊天栏提示缺失材料。
- 合成中断（如关闭终端或背包已满）后，已完成的步骤不会回滚。
- 超大 ME 网络与无线终端，以及含耐久工具或矿辞替代较多的配方链尚未充分测试。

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

- **Install**: Download `ae2-nei-autocraft-bridge-<version>.jar` from [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) into `mods/`. Multiplayer requires the exact same version on both client and server.
- **Scope**: Workbench (2×2 / 3×3) recipes only; does not use AE2 Crafting CPUs or patterns.
- **Compatibility**: Verified in-game on GTNH `2.9.0-RC-1`, `2.9.0` and `2.9.2` (Minecraft 1.7.10 / Forge 1614); hook-checked on GTNH `2.9.1`.
- **License**: [MIT](LICENSE).
