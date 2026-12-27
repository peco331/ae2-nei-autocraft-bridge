<div align="center">

# AE2 NEI AutoCraft Bridge

**在 AE2 合成终端里直接使用 GTNH NEI 书签自动合成链，原料直接从 ME 网络提取**

[![Latest Release](https://img.shields.io/github/v/release/peco331/ae2-nei-autocraft-bridge?label=Release&color=2f81f7)](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest)
[![CI](https://github.com/peco331/ae2-nei-autocraft-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/peco331/ae2-nei-autocraft-bridge/actions/workflows/ci.yml)
[![Secret Scan](https://github.com/peco331/ae2-nei-autocraft-bridge/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/peco331/ae2-nei-autocraft-bridge/actions/workflows/secret-scan.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.7.10%20%7C%20GTNH%202.9.x-orange)](#兼容性)

[安装](#安装) · [使用与快捷键](#使用) · [执行流程](#执行流程) · [兼容性](#兼容性) · [更新日志](CHANGELOG.md) · [开发说明](DEVELOPMENT.md) · [English](#english)

</div>

---

## 概述

在工作台上如何使用 NEI 书签合成链，在 ME 合成终端里便如何使用：`Shift+C` 按书签数量合成，`Shift+Ctrl+C` 仅补齐缺失数量。中间材料会先完成合成，最终成品直接进入背包，多余中间品尽量存回 ME 网络。

---

## 执行流程

```mermaid
flowchart LR
    A["NEI 收藏工作台配方链<br/>Shift+A 加入书签组"] --> B["打开 ME 合成终端<br/>指向书签组括号"]
    B --> C{"按下快捷键"}
    C -->|"Shift+C（合成物品）"| D["按书签目标数量直接执行"]
    C -->|"Shift+Ctrl+C（合成缺失）"| E["先从 ME 领取已有成品<br/>仅合成缺口部分"]
    D --> F["服务端核实 ME 库存<br/>逐级合成中间品并产出"]
    E --> F
    F --> G["成品入背包<br/>余料与多余中间品存回 ME"]
```

---

## 安装

1. 从 [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest) 下载最新的 `ae2-nei-autocraft-bridge-<版本>.jar`。
2. 退出游戏与服务端，将 JAR 放入 `mods/` 目录并移除旧版本。
   - **单人**：仅需放入客户端 `mods/`。
   - **多人**：客户端与服务端均需安装，且**版本号必须一致**（握手校验不匹配将无法进服）。
3. 无需替换 AE2、NEI 或 NEE 原版 JAR。

---

## 使用

1. 在 NEI 配方界面点击心形，收藏目标物品及中间材料的**工作台配方**。
2. 在目标配方的心形上按 `Shift+A` 将整条合成链加入书签；按住 `Ctrl` 滚动滚轮调整目标数量。
3. 打开 **ME 合成终端**，将鼠标指向书签组左侧的括号：

| 快捷键 | 行为 |
| --- | --- |
| `Shift+C` | **合成物品**：按书签数量完整制作一批，成品进入背包 |
| `Shift+Ctrl+C` | **合成缺失物品**：先从 ME 取出已有成品到背包，仅合成不足的数量 |

示例：目标为 4 个涡轮且 ME 中已有 2 个，按 `Shift+Ctrl+C` 会先取出 2 个、再合成 2 个，最终背包获得 4 个。

- 指向组内某个中间产物而非括号时，仅执行通向该产物的步骤。
- 需在 NEI 设置中启用「自动合成」，合成期间保持终端开启；快捷键以 NEI 实际键位设置为准。
- 多余中间材料与合成格余料会优先存回 ME，ME 拒收时留在背包。

> [!IMPORTANT]
> - **仅执行 2×2 / 3×3 工作台配方**，不调用 AE2 合成 CPU 或样板。若合成链需要机器配方，聊天栏会提示缺失材料与配方类型。
> - ME 网络需供电且玩家具备提取权限（存回余料需注入权限），背包需保留足够空位。
> - 断电、关闭终端或背包已满时会中途停止，已完成的步骤不会回滚。
> - 超大 ME 网络、无线终端、带耐久工具或矿辞替代较多的配方链尚未充分覆盖，遇异常欢迎提交 Issue。

---

## 兼容性

| 组件 | 已验证版本 |
| --- | --- |
| GTNH | `2.9.0-RC-1`、`2.9.0`、`2.9.2`（Minecraft 1.7.10 / Forge 1614） |
| AE2 | `rv3-beta-1078-GTNH`、`rv3-beta-1082-GTNH`、`rv3-beta-1095-GTNH`、`rv3-beta-1104-GTNH` |
| NEI | `2.8.145-GTNH`、`2.8.159-GTNH`、`2.8.171-GTNH`、`2.8.176-GTNH` |
| NotEnoughEnergistics | `1.7.45`、`1.7.50`、`1.8.0` |

游戏内实测覆盖 GTNH 2.9.0-RC-1、2.9.0 与 2.9.2；GTNH 2.9.1 已完成钩子兼容检查。其他 AE2 / NEI 分支或版本不保证兼容。版本记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 反馈问题

提交 [Issue](https://github.com/peco331/ae2-nei-autocraft-bridge/issues) 时请附带：

- 整合包版本，以及 AE2 / NEI / NEE / 本模组版本号；
- 目标配方、数量、触发快捷键及实际结果；
- 操作前后背包、ME 网络与合成格中的物品数量变化；
- 日志中含 `[AE2-NEI-Bridge]` 的片段（排查时可添加 JVM 参数 `-Dae2nei.debug=true` 开启详细日志）。

---

## 许可证与开发

- 本项目为非官方附加模组，与 GTNH、AE2 官方无关，以 [MIT](LICENSE) 许可发布；第三方声明见 [THIRD_PARTY.md](THIRD_PARTY.md)。
- 本地构建与测试说明见 [DEVELOPMENT.md](DEVELOPMENT.md)。

---

## English

Use GTNH NEI autocrafting chains (`Shift+C` Craft Items / `Shift+Ctrl+C` Craft Missing Items) directly inside AE2 Crafting Terminals, pulling ingredients from your ME network.

- **Install**: Download the latest `ae2-nei-autocraft-bridge-<version>.jar` from [Releases](https://github.com/peco331/ae2-nei-autocraft-bridge/releases/latest). For multiplayer, install the exact same version on both client and server (no modifications to AE2/NEI/NEE JARs required).
- **Compatibility**: Verified in-game on GTNH `2.9.0-RC-1`, `2.9.0`, and `2.9.2` (Minecraft 1.7.10 / Forge 1614); hook-verified on GTNH `2.9.1`.
- **Scope**: Executes workbench (2×2 / 3×3) recipes only without using AE2 Crafting CPUs or patterns.
- **License**: [MIT](LICENSE).
