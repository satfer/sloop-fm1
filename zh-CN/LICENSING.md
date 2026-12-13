# Felucca 许可说明

Felucca 是自由软件。其**代码**采用 GNU 通用公共许可证，
仅限第 3 版（`GPL-3.0-only`，全文见 `LICENSE`）。其**素材**不属于
该许可证的适用范围。图标图集 `assets/icons.png`、面板图片 `docs/panel.jpg` 以及由
`tools/gen_waves.py` 生成的鼓声（Hügelton 采样包）均为 Copyright (C) 2026 Hügelton Instruments，
保留所有权利。相关许可条款将于日后公布。SLOOP 固件不含
Hügelton 采样包。其采样鼓组由 CC0 录音（`assets/samples-cc0/KIT`）制成，
`gen_waves.py` 仅为 SLICE 引擎的演示循环提供素材，SLOOP 不构建该引擎。

Copyright (C) 2026 Leo Kuroshita (@kurogedelic), Hügelton Instruments

## 哪些属于代码（GPL-3.0-only）

本源码树中所有带有 `SPDX-License-Identifier: GPL-3.0-only` 文件头的文件（有一个源文件
使用其他标识，即下文的 `firmware/src/fm6_core.c`，来自 msfa，采用 Apache-2.0。将其编入的固件
整体采用 GPL-3.0-only）。

- 固件包括 `firmware/`（应用程序、HAL、更新加载器）
- 构建脚本和工具包括 `build.sh`、`tools/`
- 网页（安装器、编辑器）及其测试位于 `web/`（不含下文的 Fukiai 字体）
- 主机测试位于 `tests/`

你可以依照 GPL 使用、研究、修改和分享这些代码。如果你分发 Felucca 或
从中衍生的固件，还必须按同一许可证向接收者提供完整的对应
源代码。此要求也适用于出厂时内置修改版 Felucca 的
设备。

## 附加许可（GPL-3.0 第 7 条）

根据 GPL-3.0 第 7 条授予的附加许可，你可以将 Felucca 或基于它的作品
与上述 Felucca 素材组合，并传播组合后的作品。
即使 Felucca 素材未按 GPL 授权，仍可进行上述操作，前提是
同时满足以下条件。

- 对 Felucca 素材以外的每个部分遵守 GPL，并且
- 遵守为这些素材公布的条款。

Felucca 素材属于数据（波表、图标、采样数据），并非程序
代码。使用 GPL 源码搭配替代素材构建的固件镜像，或完全不使用
素材构建的固件镜像，全部受 GPL 约束。

## 第三方材料

| 内容 | 许可 | 位置 |
| --- | --- | --- |
| 乐器和鼓采样（Versilian Studios VSCO-2 CE、VCSL，以及 Sonic Pi 的 SCRCH） | CC0 1.0 | `assets/samples-cc0/`，来源见其中的 `ATTRIBUTION.txt` |
| Terminus 8×16 字体，用于 FM-1 屏幕（Terminus Bold，ter-u16b，SLOOP 2.6）和网页编辑器（常规体 ter-u16n，由 `tools/gen_webfont.py` 制成 TrueType 字体并内嵌到 `web/editor.html`） | SIL OFL 1.1 | `assets/fonts/ter-u16b.bdf`、`assets/fonts/ter-u16n.bdf`、`assets/fonts/Terminus-LICENSE.txt` |
| Fukiai 图标字体（Hügelton Instruments），仅用于网页编辑器 | MIT | `web/fukiai.ttf`、`web/FUKIAI-LICENSE.txt` |
| Leo Kuroshita 的 CrispyZebra（<https://github.com/hugelton/CrispyZebra>）。PHASE 引擎的波形来自将其振荡器移植到 C 的实现 | GPL-3.0 | `firmware/src/eng_phase.c` |
| Tony Gies 的 klattsch（<https://github.com/tgies/klattsch>），供 VOICE（共振峰）引擎设计参考，未复制代码。共振峰数据来自 Klatt（1980）和 Hillenbrand 等（1995） | MIT（klattsch） | 仅致谢 |
| Google Inc. 和 Pascal Gauthier 的 msfa，取自 Dexed（<https://github.com/asb2m10/dexed>），用于 FM6 引擎的合成部分（SLOOP 2.4），由 Leo Kuroshita 为 Felucca 1.0 移植为使用整数运算的 C 实现（Dexed 本身采用 GPL-3.0，这里只用 msfa，FM6 出厂音色程序为 Felucca 自制） | Apache-2.0 | `firmware/src/fm6_core.c`、`LICENSES/Apache-2.0-msfa.txt` |
| DaisySP（Electrosmith、Emilie Gillet）和 Rings 的共鸣弦（Emilie Gillet），用于 PHYS 引擎的模型（SLOOP 2.5，来自 Felucca 1.0，由 Leo Kuroshita 移植为定点运算） | MIT | `firmware/src/phys_dsp.c`、`firmware/src/phys_symp.c`（每个文件内均有声明） |
| 杰理 AC79 SDK。构建时从你检出的 SDK 中读取 `uboot.boot`、`cfg_tool.bin`、`eq_cfg_hw.bin` 并放入软件包。本源码树不含任何 SDK 文件 | Apache-2.0 | <https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK> |

## 贡献

欢迎按 GPL-3.0-only 提交贡献。提交即表示你同意，可根据上述第 7 条附加许可，
将你的贡献与 Felucca 素材组合。

## 商标

“Felucca”和“Hügelton Instruments”是 Hügelton Instruments 的名称。

“M-VAVE”和“FM-1”是各自所有者的商标。Felucca 是在 FM-1 硬件上运行的独立
固件，与这些商标所有者没有隶属关系，也未获得其认可或
支持。

## 无线通信

Felucca 从不启用硬件的蓝牙 / Wi-Fi 无线模块。
