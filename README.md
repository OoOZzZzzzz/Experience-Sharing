# Experience-Sharing · 经验分享

一个用于**学习与分享**的个人仓库，记录我在机械臂机器人、ESP-VoCat（喵伴）硬件复刻等方向上的学习笔记、资料整理与踩坑经验。

仓库按「软件 / 硬件 / 文档」组织：

- 软件资料：[`code/`](code/)
- 硬件资料：[`hardware/`](hardware/)
- 学习与复刻文档：[`doc/`](doc/)

---

## 目录

- [仓库结构](#structure)
- [文档导航](#docs)
  - [机械臂开源项目研究笔记](#robot-arm)
  - [ESP-VoCat（喵伴）硬件复刻与焊接经验](#vocat)
- [建议学习路线](#roadmap)
- [子目录入口](#subdirs)
- [开源许可与引用说明](#license)
- [更新日志](#changelog)

---

## 仓库结构

<a id="structure"></a>

```text
Experience-Sharing/
├── README.md              # 仓库总览（本文件）
├── LICENSE                # MIT 开源许可
├── code/                  # 软件资料入口（指向外部软件仓库）
├── hardware/              # 硬件资料入口（指向官方开源硬件）
└── doc/                   # 学习文档与复刻文档
    ├── 机械臂.md          # 机械臂开源项目研究笔记（核心文档）
    ├── Vocat复刻文档.md   # ESP-VoCat（喵伴）硬件复刻与焊接经验
    └── image/             # 文档插图
```

| 目录 | 存放内容 | 入口 |
| --- | --- | --- |
| [`code/`](code/) | 上位机 / 固件等软件资料 | [`code/readme.md`](code/readme.md) |
| [`hardware/`](hardware/) | 原理图 / PCB 等硬件资料 | [`hardware/readme.md`](hardware/readme.md) |
| [`doc/`](doc/) | 学习文档与复刻文档 | 见下方[文档导航](#docs) |

---

## 文档导航

<a id="docs"></a>

### 机械臂开源项目研究笔记

> 入口：[`doc/机械臂.md`](doc/机械臂.md)

面向**新手到进阶**的机械臂开源项目研究笔记，内容按“先建立概念，再选型，再动手”的顺序组织：

- **核心知识**：自由度（DoF）、驱动方式（舵机 / 步进 / 无刷伺服）、减速器（行星 / 谐波 / RV）、零基础学习路线。
- **开源项目**：从低成本舵机臂到 6 轴步进 / 无刷机械臂，覆盖旋臂工坊、海豚、LeRobot / SO-ARM101、ZERO、6 轴 Agent（H1）、Picker、reBot、稚晖君 Dummy-Robot 等 9 个项目，给出选型对比、项目地址、视频与 BOM。
- **严谨性说明**：客观参数与价格尽量以官方仓库、官方文档为准，并标注核验日期（2026-12-25）；无法核实的条目明确标注“待核实”，不作臆测。

![六自由度机器人](doc/image/六自由度机器人.png)

### ESP-VoCat（喵伴）硬件复刻与焊接经验

> 入口：[`doc/Vocat复刻文档.md`](doc/Vocat复刻文档.md) ｜ 软件：[`code/readme.md`](code/readme.md) ｜ 硬件：[`hardware/readme.md`](hardware/readme.md)

记录复刻 **乐鑫 ESP-VoCat（喵伴）** 官方开源硬件（[oshwhub / esp-college / echoear](https://oshwhub.com/esp-college/echoear)，GPL-3.0）的过程，涵盖：

- 电源板（BaseBoard）与主控板（CoreBoard）的分步焊接顺序、供电测试与防短路检查。
- 0402 / QFN / DSBGA 器件的手工焊接工艺（电烙铁 + 热风枪，无需加热台）。
- 官方器件位号对照、22.1 kΩ 反馈电阻替代方案、BQ27220 I2C 报错排查、屏幕接口与排线方向等避坑经验。

完整固件、软件与更多细节见 [VoCat_Replication](https://github.com/OoOZzZzzzz/VoCat_Replication)（基于小智 AI 2.4.2 二次修改，ESP-IDF 6.0.2）。

![VoCat](doc/image/VoCat.gif)

> 复刻有风险，焊接需谨慎；请先确认板卡版本（v1.0 / v1.2）并对照官方原理图操作。

---

## 建议学习路线

<a id="roadmap"></a>

**机械臂方向**

1. 读 [`doc/机械臂.md`](doc/机械臂.md) 第 1 节建立自由度、驱动方式与减速器的认知框架。
2. 对照第 2 节选型速查表，按预算和目标选择项目。
3. 从低成本舵机臂（海豚 / 旋臂工坊）练手 → LeRobot / SO-ARM101 学习遥操作与模仿学习 → ZERO 学习步进与运动学 → 视加工与调试能力挑战 Picker / reBot / Dummy。
4. 若只做一件事：先把 Craig 教材前几章和一个能真正跑起来的项目结合起来。

**嵌入式 / 硬件焊接方向**

1. 看 [`hardware/readme.md`](hardware/readme.md) 了解官方开源硬件来源。
2. 跟 [`doc/Vocat复刻文档.md`](doc/Vocat复刻文档.md) 按模块完成焊接与分步测试。
3. 到 [`code/readme.md`](code/readme.md) 获取固件与软件资料，烧录并调通。

---

## 子目录入口

<a id="subdirs"></a>

| 目录 | 说明 | 当前内容 |
| --- | --- | --- |
| [`code/`](code/) | 软件资料 | 上位机、固件等，详见 [VoCat_Replication / software](https://github.com/OoOZzZzzzz/VoCat_Replication/tree/master/software) |
| [`hardware/`](hardware/) | 硬件资料 | 原理图、PCB 等，详见 [官方开源硬件（oshwhub）](https://oshwhub.com/esp-college/echoear) |

---

## 开源许可与引用说明

<a id="license"></a>

本仓库文档采用 [MIT License](LICENSE) 开源。

仓库中引用的外部项目、图片、视频、固件与硬件设计版权归原作者所有，仅供学习交流；各项目的具体授权请以原仓库为准，例如：

- ESP-VoCat 官方开源硬件：GPL-3.0
- SO-ARM100 / LeRobot：Apache-2.0
- 6 轴 Agent（H1）：GPL-3.0
- reBot-DevArm：硬件 CERN-OHL-W-2.0，软件 Apache-2.0
- 稚晖君 Dummy-Robot：仓库未声明许可证，二次使用需注意授权

如发现错误或链接失效，欢迎通过 [Issue](https://github.com/OoOZzZzzzz/Experience-Sharing/issues) 指出。

---

## 更新日志

<a id="changelog"></a>

| 日期 | 更新内容 |
| --- | --- |
| 2026-12-25 | 全面事实核对：修订机械臂文档（自由度、驱动、项目成本与链接、去除伪引用）；重写 VoCat 复刻文档并转 UTF-8；更新 README 导航与许可说明。 |
| 2026-10-05 | 新增仓库总览 README；机械臂文档重构为 GitHub 友好版。 |
| 2026-10-04 | 机械臂文档大改：补充核心知识速览、选型对比、学习路线。 |
