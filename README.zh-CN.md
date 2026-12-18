<p align="right"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

<div align="center">

<img src="docs/assets/readme/actingcommand-icon.png" width="76" alt="ActingCommand">

<h1>ActingCommand</h1>

<p><strong>Windows x64 多实例手游自动化系统</strong><br/>声明式标准包 · 常驻 Rust 调度内核 · 视觉驱动执行 · 日常任务本地离线运行（无 LLM 依赖）</p>

<p>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-1f2328?style=flat-square&labelColor=0d1117" alt="Windows x64">
  <img src="https://img.shields.io/badge/core-Rust-3b434b?style=flat-square&labelColor=0d1117" alt="Rust">
  <img src="https://img.shields.io/badge/console-Slint-3b434b?style=flat-square&labelColor=0d1117" alt="Slint">
  <img src="https://img.shields.io/badge/status-0.12%20pre--release-8a6d3b?style=flat-square&labelColor=0d1117" alt="0.12 pre-release">
  <img src="https://img.shields.io/badge/license-AGPL--3.0%20%2F%20GPL--3.0-2d333b?style=flat-square&labelColor=0d1117" alt="License">
</p>

<p>
  <a href="https://github.com/HS7097/ActingCommand-Runtime">Runtime</a> ·
  <a href="https://github.com/HS7097/ActingCommand-UI">UI</a> ·
  <a href="#制品与部署">制品与部署</a> ·
  <a href="#运行架构">运行架构</a> ·
  <a href="#调度语义">调度语义</a> ·
  <a href="#标准包">标准包</a> ·
  <a href="#lab-与-mcp">Lab 与 MCP</a> ·
  <a href="https://github.com/HS7097/ActingCommand/issues">Issues</a>
</p>

</div>

---

> [!IMPORTANT]
> `0.12` 系列处于预发布阶段，Runtime、UI 与标准包独立发版。当前公开制品**不含**四游标准包、游戏估值数据或完整离线安装集。伞仓旧版归档 [v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) 的安装布局、账本与标准包均不可与 `0.12` 混用。

## 制品与部署

| 来源 | 制品 | 运行入口与职责 |
|---|---|---|
| [Runtime Releases](https://github.com/HS7097/ActingCommand-Runtime/releases) | `actingcommand-runtime-<sha>.zip` | `actingcommand-actingd.exe` · 常驻调度、视觉执行、恢复与账本写入 |
| 同版 Runtime Release | `actingcommand-tools-<sha>.zip` | `actinglab.exe` · CLI；`actinglab-mcp.exe` · stdio MCP；`actingwatch.exe` · 看门狗 |
| [UI Releases](https://github.com/HS7097/ActingCommand-UI/releases) | `acui-windows-<sha>.zip` | `acui.exe` · Slint 原生监控台；`acsetup.exe` · 离线安装向导 |

### 单根部署（PowerShell）

目录约定：`.\release\` 存放同版 Runtime / Tools 原始 ZIP 与 `SHA256SUMS`；`.\tools\` 与 `.\ui\` 分别为经哈希校验的 Tools、UI 展开目录；`.\AC\` 为新建或空目标根。

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
.\ui\acui.exe --root "$PWD\AC" --lang zh
```

- `new` 仅初始化配置与状态目录，不启动 `actingd` 或绑定实例；已有安装省略该步。
- `--root` 指向包含 `actingd.config.json` 的安装根。
- `acsetup` 消费预组装的离线安装集，不从 GitHub Releases 拉取依赖。

> [!WARNING]
> 组件兼容性以各制品 `BUILD-MANIFEST.json` 声明的接口修订为准，核心关注 `ledger`、`runtime-client`、`actingd-config` 与 `package`，不以版本号字面一致作为依据。部分账本升级为**单向不可逆**；部署前请核对目标版本随附的 `INSTALL.md` 与 [Release Notes](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/RELEASE-NOTES.md)。

## 运行架构

```mermaid
flowchart TB
    subgraph Declarative["声明与离线建模层"]
        P["标准包 · catalog / schedule / goals / control"]
        M["acmodel (Python 3.13) · 离线估值与阈值导出"]
        M -.->|配置绑定| P
    end

    subgraph Core["常驻内核与持久化层"]
        R["actingd (Rust) · 调度 / 视觉执行 / 恢复与隔离"]
        L[("SQLite 账本 · 事件流与证据帧摘要索引")]
        R --> L
    end

    subgraph Execution["设备执行面"]
        D["Windows 模拟器 / Android & iOS 真机"]
    end

    subgraph Control["观测与运维控制面"]
        U["acui (Slint) · 实时画面 / 资源池 / 目标"]
        T["Lab · actinglab (CLI) & actinglab-mcp (stdio)"]
    end

    P --> R
    D -->|帧采集| R
    R -->|输入注入| D
    R <-->|状态与调度控制| U
    L -->|在线 / 离线只读| U
    T <-->|诊断 / 录制 / 运维| R
```

- **Runtime**：按实例维护观测读数、任务历史、资源预算与设备占用状态。多应用共享同一物理设备时，由设备组协调前台切换与执行序列；空闲策略可关闭应用或停止模拟器，并在下一轮窗口前安排唤醒。
- **视觉执行**：依据任务包声明校验入口条件、目标区域与动作后置画面，支持模板匹配、颜色判定、OCR、ONNX 推理、组合谓词与数值比对。OCR 与神经网络所需的模型文件及 ONNX Runtime 单独部署。对于特定流程，线性任务包亦支持通过 `external-proxy` 协议在受控进程树内调用外部执行程序。
- **恢复与隔离**：按标准结果码与实例配置决策重试、恢复流或局部暂停。单实例异常可局部隔离；配置、账本等共享组件故障保留各自错误等级处理。
- **监控台**：通过 Runtime 接口控制调度、检视实时画面与资源池、注册模拟器应用并编辑目标。账本按应用、任务与时间窗检索；证据帧按内容摘要索引，保留周期独立于事件记录。退出监控台不终止后台调度。

> **契约与参考**：[运行接口](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/runtime-interface.md) · [设备组](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/device-group.md) · [视觉模型](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/vision-model-folders.md) · [监控台参考](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.zh-CN.md)

## 调度语义

调度器每轮将时钟时隙、实例事实、历史结局与资源池读数投影到统一决策面。触发谓词成立仅生成候选；暂停状态、设备租约、前置依赖、运行预算与资源水位仍可阻止派发。

### 实例内排序

同一优先级层级中参与估值的候选按单位时间净收益 $B / E$ 降序排列，其中 $B$ 为综合目标缺口、产出价值与消耗成本后的净收益，$E$ 为预计执行时长。对两个正收益候选采用交叉乘法比较，避免浮点舍入引入排序漂移：

$$B_1 \times E_2 \;\text{ vs }\; B_2 \times E_1$$

常规估值路径下，收益未知或非正的候选会被延后并记录对应原因。

### 跨实例分配

各游戏采用独立的估值量纲，业务任务按实例轮次参与分配，不将不同游戏的原始权重直接混排。维护任务、随链任务及资源满仓时的消耗顺序由独立规则约束。

### 资源池水位约束

带水位线的资源池满足严格偏序约束：

$$0 \le \text{hard\_line} < \text{stop\_line} \le \text{trigger\_line} \le \text{capacity}$$

例如，体力池配置为触发线 `110`、停止线 `60`、硬下限 `30` 时，读数触及 `110` 后可按规则连续安排多轮消耗，单轮预算仍受硬下限约束。实际评估会同步扣减已派发但尚未反映到画面读数中的在途消耗。

> **契约与参考**：[调度契约](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/scheduling/README.md) · [事实存储](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/instance-fact-store.md) · [挂起策略](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/policy-suspension.md)

## 标准包

程序与游戏数据严格解耦。每款游戏的标准包由任务包、资源声明与排程规则构成；同一任务包可被多条规则复用，规则亦可按上下文声明差异化业务值。

### 声明契约

| 声明文件 | 职责边界 |
|---|---|
| [`pack-catalog.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/pack-catalog.md) | 包名、分组、消耗与产出、价值来源及按规则区分的变体；启用 `catalog_business` 时参与排程合成 |
| [`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-schedule.md) | 触发谓词、前置依赖、资源池、预算、失败处理与暂缓项 |
| [`goals.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-goals.md) | 监控台可编辑的目标与变量，用户配置按应用隔离持久化 |
| `control.json` 与任务资源 | 入口判定、识别区域、动作序列、后置条件、读数与结局码 |
| `bundle.json` | 标准包构建来源与内容清单 |

### 内部适配范围与运行环境

下列流程处于内部集成验证阶段，实际覆盖受区服、语言、屏幕布局与客户端版本影响：

| 游戏 | 验证场景 |
|---|---|
| 明日方舟 | 基建收取、信用商店、资源关卡、库存读取 |
| 碧蓝航线 | 委托、科研、资源回收、连续出击 |
| 蔚蓝档案 | 咖啡厅、制造、关卡扫荡、商店 |
| 少女前线 2：追放 | 补给作战、心智勘测、茶歇、活动兑换 |

主验证环境为 Windows 11 + MuMu。标准包以 `1280×720` 为坐标基准，更高分辨率的同宽高比画面等比缩放映射，非 16:9 比例通过显式显示布局规则与声明锚点（`display_anchor`）映射。Android 与 iOS 真机分别配置设备绑定、采帧与输入后端（含 Android 真机后端 `acipb` 与 iOS 桥 `acib`）；iOS 已完成多应用轮换实测，真机长周期调度持续验证中。

### 离线建模

[acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) 为独立的 Python 3.13 离线建模工具，负责经济规划、资源定价、阈值导出与绑定校验；游戏专用的角色、装备与场景模型独立维护。离线估值、配置绑定与在线调度为三个分离阶段，日常调度执行不依赖 Python 求解器。

## Lab 与 MCP

`actinglab` 与 `actinglab-mcp` 共用同一套[操作表](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json)，当前构建可用命令面以 `actinglab help <命令>` 为准。

| 范围 | 核心操作 |
|---|---|
| 实例与生命周期 | `instance add`、`up`、`status`、`down` |
| 调度与故障诊断 | `schedule` 检视本轮候选与未派发原因；`diagnose` 按时间窗汇总异常 |
| 录制管线 | `record start`、`record mark`；`record archive` 保留素材，`record stop` 生成任务包 |
| 标准包维护 | `standard-pack` 子命令：`adopt`、`check`、`compose`、`trial`、`build`；部署放置使用 `place` |

[录制、试跑](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md)与长期排程相互隔离；录制期间的暂停归属、试跑范围与最终启用状态均需独立核对。

MCP 通道采用本地 stdio。按 [MCP 手册](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md) 部署 `actinglab-mcp` 后，执行 `.\AC\tools\actinglab.exe --json mcp config --client codex` 仅输出注册片段，不改写客户端配置。`--list` 仅过滤 `tools/list` 枚举输出，不构成调用权限边界；外部客户端如何处理所读取的画面与记录取决于其自身配置。

## 维护与反馈

- **文档索引**：[Runtime 参考](https://github.com/HS7097/ActingCommand-Runtime/blob/main/REFERENCE.zh-CN.md) · [Windows 部署](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md) · [结果码索引](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/outcome-codes/index/README.md) · [UI 参考](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.zh-CN.md) · [建模工具](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md)
- **历史路径说明**：本仓 `bundles/`、`docs/` 内的早期制品及 `skills/` 中的历史命令仅适用其各自标注版本。
- **问题报告**：请提交至 [Issues](https://github.com/HS7097/ActingCommand/issues)，附组件版本或提交哈希、系统与后端、复现条件、预期结果、实际结果码及脱敏后的最小证据；切勿公开完整配置、账本或账号数据。

## 项目编制

| 角色 | 成员 / 模型 |
|---|---|
| 首席执行官 兼 董事长 | HS7097 |
| 首席技术官 兼 首席架构师 | Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5 |
| 董事会秘书 兼 首席审计官 | Claude Opus 5.5 · GPT‑6.3 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini‑4 Neon |
| 首席技术工程师 | GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5 |
| 运维总监 | Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra |
| 运维主管 | GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017 |
| 业务运营组长 | Gemini‑4 Carbon · Gemini‑4 Argon · Gemini‑4 Neon · Gemini‑4 Hydrogen |

## 许可与致谢

本仓与 Runtime 使用 [AGPL-3.0-only](LICENSE)，UI 使用 [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE)。明日方舟任务包使用了来自 MaaAssistantArknights 的界面模板图（AGPL-3.0-only）。游戏名称与素材归各自权利人所有。详见[许可策略](LICENSE_POLICY.md)与[第三方声明](NOTICE.md)。本项目独立开发，使用范围以相应游戏和区服的规则为准。
