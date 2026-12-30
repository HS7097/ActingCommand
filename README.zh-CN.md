<p align="right"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

<div align="center">

<img src="docs/assets/readme/actingcommand-icon.png" width="76" alt="ActingCommand">

<h1>ActingCommand</h1>

<p><strong>Windows x64 多实例手游自动化系统</strong><br/>声明式标准包 · 常驻 Rust 调度内核 · 视觉驱动执行 · 日常调度无需大语言模型</p>

<p>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-1f2328?style=flat-square&labelColor=0d1117" alt="Windows x64">
  <img src="https://img.shields.io/badge/core-Rust-3b434b?style=flat-square&labelColor=0d1117" alt="Rust">
  <img src="https://img.shields.io/badge/console-Slint-3b434b?style=flat-square&labelColor=0d1117" alt="Slint">
  <img src="https://img.shields.io/badge/status-0.12%20pre--release-8a6d3b?style=flat-square&labelColor=0d1117" alt="0.12 pre-release">
  <img src="https://img.shields.io/badge/license-AGPL--3.0%20%2F%20GPL--3.0-2d333b?style=flat-square&labelColor=0d1117" alt="License">
</p>

<p>
  <a href="https://github.com/HS7097/ActingCommand-Runtime/blob/main/README.zh-CN.md">Runtime</a> ·
  <a href="https://github.com/HS7097/ActingCommand-UI/blob/main/README.zh-CN.md">UI</a> ·
  <a href="#组件与接口">组件与接口</a> ·
  <a href="#运行架构">运行架构</a> ·
  <a href="#标准包">标准包</a> ·
  <a href="#lab-与诊断">Lab 与诊断</a> ·
  <a href="https://github.com/HS7097/ActingCommand/issues">Issues</a>
</p>

</div>

---

## 组件与接口

0.12 为**预发布系列**，各组件独立发版。公开制品不含游戏标准包、游戏专用估值数据或离线安装集。

| 发布 | 制品 | 入口 |
|---|---|---|
| [Runtime v0.12.202](https://github.com/HS7097/ActingCommand-Runtime/releases/tag/v0.12.202) | 同一提交的 `actingcommand-runtime-<sha>.zip` + `actingcommand-tools-<sha>.zip` | `actingcommand-actingd.exe` · Lab CLI/MCP · 账本读取器 · 看门狗 · 设备桥 |
| [UI v0.12.94](https://github.com/HS7097/ActingCommand-UI/releases/tag/v0.12.94) | `acui-windows-<sha>.zip` | `acui.exe` · `acsetup.exe` 另需本地 `install-set.json` 及其全部文件，不联网下载 |
| [Umbrella v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) | `acsetup-full-v0.11.4.exe` · 三款游戏资源包 | 历史套件。安装布局、账本与标准包均不可与 0.12 混用。 |

**[接口契约](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/component-interfaces.md)。** UI v0.12.94 构建基线为 Runtime v0.12.198。单根部署下，[v0.12.202](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/distribution/windows/component-interfaces.json) 与 [v0.12.94](https://github.com/HS7097/ActingCommand-UI/blob/v0.12.94/component-interfaces.json) 的交集为 `actingd-config` 5–77、`runtime-client` 18–45。UI 可读 `ledger` 21、`runtime-outcomes` 1。Runtime 接受 `package` 3–59，拒绝 A/B 根及槽位。部分账本升级不可逆。

[UI 主线未发布改动](https://github.com/HS7097/ActingCommand-UI/compare/v0.12.94...a976b05958536902bb723eff3475c57cacb2d33a)：移除 A/B 选择、登记应用时挂接执行器、向导按应用指定 MAA 目录。v0.12.94 已支持为现有应用管理执行器。

### 部署

按各版 `SHA256SUMS` 与 `BUILD-MANIFEST.json` 校验。`.\release\` 只放 Runtime、Tools 原始 ZIP 及校验清单；`.\tools\` 和 `.\ui\` 分别为对应的解压目录。缺少 `release-facts.json` 时，`new` 会以 `release_unconfirmed` 提示发布来源未核实。

```powershell
# 仅新根或空根。无标准包、无绑定，不启动守护进程。
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
```

[Lab 安装命令](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/install-cli.md)：`place` · [`vision check`](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/vision-model-folders.md)（另备模型与 ONNX Runtime）· `instance add`（初始暂停 `instance.added`，`up` 后按实例执行 `resume <alias>`）· `check-config`。退出 `acui` 不会停止 `actingd`，正式停机用 `down`。

```powershell
# 已配置的现有根。Runtime 在运行时跳过 up。
.\AC\tools\actinglab.exe up
.\ui\acui.exe --root "$PWD\AC" --lang zh
```

## 运行架构

```mermaid
flowchart TB
    M["acmodel · Python 3.13"] -.->|离线绑定| P["标准包"]
    P --> R["actingd · Rust 调度与执行内核"]
    U["acui · Slint"] <-->|控制与在线查询| R
    T["Lab · CLI / stdio MCP"] <-->|运维与诊断| R
    R <-->|取帧与输入| D["MuMu / Android / iOS"]
    R --> L[("SQLite 账本 · 事件与证据索引")]
    L -->|离线只读| U
```

- **[调度](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/scheduling/README.md)**：时钟、事实、结果 → 依赖、预算与租约 → 派发。同一应用同层常规估值任务按净收益 / 预计耗时排序，跨应用按轮次分配。资源池计入在途消耗与资源账变动。声明水位的 V2 池满足 `0 ≤ hard_line < stop_line ≤ trigger_line ≤ capacity`，`trigger_line` 默认为 `capacity`。
- **监控台**：调度控制、按应用设定目标、资源池余额、免打扰时段、空闲与待机策略、实时画面及账本只读查询。
- **执行**：模板、颜色、OCR、ONNX → 导航、动作与后置判定 → 失败恢复或挂起。[外部步骤](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/external-proxy.md)支持临时借出设备或代理访问。
- **[设备](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/device-binding.md)**：Windows 11 + MuMu（主验证环境，Nemu 触控须配 Nemu 取帧）、安卓 USB（ADB、scrcpy、可选 InputBridge 后端 `acipb`）、iOS（Lab 负责绑定，Runtime 经 `acib` 操作设备）。已发布向导的手机端仅支持安卓连接与画面查看。Runtime 以每台设备一份租约串行调度共用设备的前台应用。真机长周期调度仍在验证中。
- **[屏幕](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/display-adapter.md)**：识别与输入共用坐标映射，常见基准 `1280×720`，缩放比 ≥ 1。宽屏、安全区需布局规则与目标锚点。

## 标准包

- **[组成](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/package-reference.md)**：`bundle.json` 索引内容，`interfaces.json` 声明接口修订。`applications.json`、`maintenance.json` 声明区服和维护角色；`control.json` 与资源定义任务。启用 `catalog_business` 时 `pack-catalog.json` 提供各规则的业务值。[`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/standard-pack-schedule.md) 声明排程，`goals.json` 定义按应用隔离的目标。
- `place <bundle.zip> --plan` 预览变更。实际变更须提供 `--authorization <reference>`，并为 `enters` 每项各写一次 `--enables <package_id>`。[试跑](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/standard-pack-trial.md)不启用调度。
- [`acmodel`](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md)（UI 源码仓）：离线经济优化、定价、阈值与绑定检查。在线调度不依赖 Python。
- 内部验证场景随区服和版本而异：明日方舟（基建、信用商店）、碧蓝航线（委托、出击）、蔚蓝档案（咖啡厅、扫荡）、少女前线 2：追放（补给作战、心智勘测）。

## Lab 与诊断

| [操作表](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/lab-operations.json) | `actinglab help <命令词>` |
|---|---|
| [录制](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/lab-recording.md)与制包 | `record start` → `record mark` → `record stop` 或 `record archive` · `standard-pack` 子命令：`adopt`、`check`、`compose`、`ready`、`build` |
| [stdio MCP](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/apps/actinglab-mcp/MANUAL.md) | 已装 MCP 时，将 `tools\actingcommand-mcp-entry-g2.exe` 一次性复制到 `mcp-entry\g2\`。`actinglab --json mcp config --client codex` 仅输出注册片段。`--list` 仅筛选 `tools/list` 枚举结果。 |
| [运行证据](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/problem-report.md) | `status` · `schedule` · `diagnose --since 24h` · `run evidence <id>` · `report export`。反馈仅附版本、后端、结果码与脱敏证据。 |
| 账本副本 | `.\ui\acui.exe --state-root "$PWD\state-copy" --source offline`。实时画面走共享内存；证据帧与事件独立保留。 |

## 许可与致谢

本仓与 Runtime 使用 [AGPL-3.0-only](LICENSE)，UI 使用 [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE)。明日方舟任务包使用了来自 MaaAssistantArknights 的界面模板图（AGPL-3.0-only）。游戏名称与素材归各自权利人所有。详见[许可策略](LICENSE_POLICY.md)与[第三方声明](NOTICE.md)。本项目独立开发，使用范围以相应游戏和区服的规则为准。

## 项目编制

各岗位内按模型发布日期从新到旧排列。

| 角色 | 成员 / 模型 |
|---|---|
| 首席执行官 兼 董事长 | HS7097 |
| 首席技术官 兼 首席架构师 | GPT‑6.3 Astra · Claude Fable 5.2 · Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5 |
| 董事会秘书 兼 首席审计官 | GPT‑6.3 Astra · Gemini‑4 Neon · Claude Fable 5.2 · Claude Opus 5.5 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 |
| 首席技术工程师 | Claude Opus 5.6 · GPT‑6.3 Astra · Claude Opus 5.5 · GPT‑6 Astra · GPT‑5.6 Sol · GPT‑5.5 |
| 运维总监 | Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra |
| 运维主管 | DeepSeek V4.1 Flash 1017 · GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak |
| 业务运营组长 | Gemini‑4 Neon · Gemini‑4 Hydrogen · Gemini‑4 Carbon · Gemini‑4 Argon |
