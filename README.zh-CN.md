<p align="right">🌐 <a href="./README.md">English</a> · <b>简体中文</b></p>

# <img src="docs/assets/readme/actingcommand-icon.png" width="42" alt=""> ActingCommand

**Windows x64 多实例手游自动化系统。** 以声明式标准包描述游戏流程，由常驻 Rust 内核按资源约束和预期收益调度，基于画面识别执行。日常任务在本机运行，无需接入大语言模型。

<div align="center">

**首席执行官 兼 董事长** — HS7097<br/>
**首席技术官 兼 首席架构师** — Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5<br/>
**董事会秘书 兼 首席审计官** — Claude Opus 5.5 · GPT‑6.3 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini‑4 Neon<br/>
**首席技术工程师** — GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5<br/>
**运维总监** — Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra<br/>
**运维主管** — GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017<br/>
**业务运营组长** — Gemini‑4 Carbon · Gemini‑4 Argon · Gemini‑4 Neon · Gemini‑4 Hydrogen

</div>

[Runtime](https://github.com/HS7097/ActingCommand-Runtime) · [UI](https://github.com/HS7097/ActingCommand-UI) · [调度语义](#调度语义) · [标准包](#标准包) · [Lab 与 MCP](#lab-与-mcp) · [Issues](https://github.com/HS7097/ActingCommand/issues)

## 制品与部署

`0.12` 系列为预发布，Runtime、UI 与标准包独立发版。当前公开制品不含四游标准包、游戏估值数据或完整离线安装集。伞仓 [v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) 为旧版归档，安装布局、账本与标准包不与 `0.12` 混用。

| 来源 | 制品 | 运行入口 |
|---|---|---|
| [Runtime Releases](https://github.com/HS7097/ActingCommand-Runtime/releases) | `actingcommand-runtime-<sha>.zip` | `actingcommand-actingd.exe` · 调度、执行、恢复、账本 |
| 同一 Runtime Release | `actingcommand-tools-<sha>.zip` | `actinglab.exe` · CLI；`actinglab-mcp.exe` · MCP；`actingwatch.exe` · 看门狗 |
| [UI Releases](https://github.com/HS7097/ActingCommand-UI/releases) | `acui-windows-<sha>.zip` | `acui.exe` · Slint 监控台；`acsetup.exe` · 离线安装向导 |

**单根部署 / PowerShell**　`.\release\` 存放同版 Runtime / Tools 原始 ZIP 与 `SHA256SUMS`；`.\tools\`、`.\ui\` 分别为校验后的 Tools、UI 展开目录；`.\AC\` 为新根或空目录。

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
.\ui\acui.exe --root "$PWD\AC" --lang zh
```

`new` 初始化配置和状态目录，不启动 `actingd` 或绑定实例。已有安装省略 `new`。`--root` 指向含 `actingd.config.json` 的安装根。`acsetup` 消费预组装的安装集，不从 Releases 拉取依赖。

兼容性以各制品 `BUILD-MANIFEST.json` 中的接口修订为准，尤其是 `ledger`、`runtime-client`、`actingd-config` 和 `package`。账本存在单向升级，部署前核对目标版本随附的 `INSTALL.md` 与 [Release Notes](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/RELEASE-NOTES.md)。

## 运行架构

```mermaid
flowchart LR
    P["标准包 · 规则与视觉资源"] --> R["actingd · 调度与执行"]
    D["模拟器 / 移动设备"] -->|画面| R
    R -->|输入| D
    R --> L["SQLite 账本与证据索引"]
    R <-->|状态与控制| U["acui · 监控台"]
    L -->|离线只读| U
    T["Lab · CLI / MCP"] <-->|查询与操作| R
```

- **Runtime** 按实例维护读数、任务历史、资源预算和设备占用状态。应用共享同一物理设备时，设备组协调前台切换和执行顺序。空闲策略可关闭应用或停止模拟器，并为下一轮任务安排唤醒。
- **视觉执行** 按任务包声明匹配入口、目标区域和动作后的页面状态。支持模板、颜色、OCR、ONNX 推理、组合条件及数值比对。OCR 与神经网络所需的模型和 ONNX Runtime 单独部署。
- **恢复与隔离** 按结果码和实例配置选择重试、恢复或暂停。单实例故障可局部隔离；配置、账本等共享组件故障按各自的错误等级处理。
- **监控台** 通过 Runtime 接口管理调度、查看实时画面和资源池、设置目标。账本按应用、任务和时间检索；证据帧按内容摘要索引，保留期独立于事件记录。退出监控台不终止后台调度。

[运行接口](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/runtime-interface.md) · [设备组](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/device-group.md) · [视觉模型](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/vision-model-folders.md) · [监控台参考](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.zh-CN.md)

## 调度语义

调度器把时隙、实例事实、历史结局和资源池读数投影到同一轮决策中。触发条件成立只产生候选；暂停、设备租约、前置任务、运行预算和资源约束仍可阻止派发。

**实例内排序。** 同一层级中参与估值的候选按单位时间净收益 `B / E` 降序比较。`B` 是结合目标缺口、产出价值和消耗成本后的净收益，`E` 是预计执行时长。对于两个正收益候选，比较 `B₁ × E₂` 与 `B₂ × E₁`，避免浮点舍入改变顺序。常规估值路径中，收益未知或非正的候选延后，并给出对应原因。

**跨实例分配。** 各游戏有自己的估值单位，业务任务按实例轮次参与分配，不把不同游戏的原始权重直接放在一起排名。维护任务、随链任务及资源满仓时的消耗顺序有独立规则。

**资源池。** 带水位约束的池满足 `0 ≤ hard_line < stop_line ≤ trigger_line ≤ capacity`。例如，体力在 110 触发消耗、60 停止、30 为硬下限时，达到触发线后可按规则连续安排多轮，单轮预算仍受硬下限限制。实际计算还要扣除已派发、尚未反映到读数中的消耗。

[调度契约](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/scheduling/README.md) · [事实存储](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/instance-fact-store.md) · [挂起策略](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/policy-suspension.md)

## 标准包

程序与游戏数据分离。每款游戏的标准包由若干任务包、资源声明和排程规则组成。一个任务包可被多条规则引用，规则也可声明特定场景的业务值。

| 声明 | 职责 |
|---|---|
| [`pack-catalog.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/pack-catalog.md) | 包名、分组、消耗与产出、价值来源及按规则区分的变体。启用 `catalog_business` 时参与排程合成。 |
| [`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-schedule.md) | 触发谓词、依赖、资源池、预算、失败处理与暂缓项。 |
| [`goals.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-goals.md) | 监控台可编辑的目标与变量；用户设置按应用保存。 |
| `control.json` 与任务资源 | 入口、识别区域、动作、后置条件、读数与结局。 |
| `bundle.json` | 标准包的构建来源与内容清单。 |

**内部适配范围**　下列流程处于分项验证阶段，覆盖受区服、语言、屏幕布局及客户端版本影响。

| 游戏 | 验证场景 |
|---|---|
| 明日方舟 | 基建收取、信用商店、资源关卡、库存读取 |
| 碧蓝航线 | 委托、科研、资源回收、连续出击 |
| 蔚蓝档案 | 咖啡厅、制造、关卡扫荡、商店 |
| 少女前线 2：追放 | 补给作战、心智勘测、茶歇、活动兑换 |

主验证环境为 Windows 11 与 MuMu。标准包以 `1280×720` 为坐标基准，较大的同宽高比画面可等比映射，其他比例依赖显式布局规则。Android 与 iOS 真机分别配置设备绑定、截屏和输入后端；iOS 已有多应用轮换实测，真机长周期调度仍在验证。

[acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) 为独立的 Python 3.13 离线建模工具，支持经济规划、资源定价、阈值导出及绑定校验。游戏专用的角色、装备与场景模型独立维护。离线估值、配置绑定和在线调度是三个不同阶段，运行日常任务不依赖 Python 求解器。

## Lab 与 MCP

`actinglab` 和 `actinglab-mcp` 共用[操作表](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json)。实际可用命令以构建内的 `actinglab help <命令>` 为准。

| 用途 | 操作 |
|---|---|
| 实例与生命周期 | `instance add`、`up`、`status`、`down` |
| 诊断 | `schedule` 查看本轮候选与未派发原因；`diagnose` 按时间窗汇总异常 |
| 录制 | `record start`、`record mark`；`record archive` 保留材料，`record stop` 生成任务包 |
| 标准包维护 | `standard-pack` 子命令：`adopt`、`check`、`compose`、`trial`、`build`；放置使用 `place` |

[录制、试跑](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md)与长期排程分别控制。录制期间的暂停归属、试跑范围和最终启用状态均需单独核对。

MCP 采用本地 stdio。按 [MCP 手册](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md) 部署 G2 入口后，`.\AC\tools\actinglab.exe --json mcp config --client codex` 输出注册片段，不写入客户端。`--list` 仅过滤 `tools/list` 的枚举结果，不构成调用权限边界。外部客户端如何处理所读取的画面和记录，取决于其配置。

## 维护与反馈

- [Runtime 参考](https://github.com/HS7097/ActingCommand-Runtime/blob/main/REFERENCE.zh-CN.md) · [Windows 部署](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md) · [结果码索引](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/outcome-codes/index/README.md)
- [UI 参考](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.zh-CN.md) · [建模工具](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md)
- 本仓 `bundles/`、`docs/` 内的早期制品与 `skills/` 中的历史命令以各自标注版本为准。
- [问题报告](https://github.com/HS7097/ActingCommand/issues)：附组件版本或提交、系统与后端、复现条件、预期结果、实际结果码及脱敏后的最小证据。请勿公开完整配置、账本或账号信息。

## 许可与致谢

本仓和 Runtime 使用 [AGPL-3.0-only](LICENSE)，UI 使用 [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE)。明日方舟任务包使用了来自 MaaAssistantArknights 的界面模板图（AGPL-3.0-only）。游戏名称和素材归相应权利人所有。详见[许可策略](LICENSE_POLICY.md)和[第三方声明](NOTICE.md)。 本项目独立开发，使用范围以相应游戏和区服的规则为准。
