<p align="right">🌐 <a href="./README.md">English</a> · <b>简体中文</b></p>

# <img src="docs/assets/readme/actingcommand-icon.png" width="42" alt=""> ActingCommand

**在一台 Windows 电脑上，安排几款手游的日常任务。** 哪项委托可以领取、哪款游戏的体力快满了、刚才那次任务为什么没跑，都可以在同一个窗口查看。平时由本机程序按规则执行，不需要开着聊天窗口，也不消耗大模型额度。

> [!IMPORTANT]
> **只想下载安装，直接跑游戏日常？请先等一等。** 目前公开的是 `0.12` 预览版程序。告诉程序“这款游戏里该看哪里、做什么”的**游戏任务包**，以及包含它们的**完整安装包**，都还没有公开发布。只装程序，列表里不会自动出现游戏。

<details>
<summary>项目成员</summary>

**首席执行官 兼 董事长** — HS7097<br/>
**首席技术官 兼 首席架构师** — Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5<br/>
**董事会秘书 兼 首席审计官** — Claude Opus 5.5 · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini Neon · Astra 6.3<br/>
**首席技术工程师** — GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5<br/>
**运维总监** — GPT‑6 Astra<br/>
**运维主管** — GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017<br/>
**业务运营组长** — Gemini‑4 Carbon · Gemini‑4 Argon · Gemini Neon · Gemini Hydrogen

</details>

## 我现在适合用吗？

| 我想做什么 | 现在怎么选 |
|---|---|
| 我只想选好游戏，点一下就开始 | 先看本页了解进展，等[本仓发布页](https://github.com/HS7097/ActingCommand/releases)明确提供新版完整安装包。现在不用下载任何东西。 |
| 我已经有一套能用的安装，想看看任务在做什么 | 打开监控台 `acui.exe`，在左侧选设备和应用。见[第一次打开监控台](#第一次打开监控台)。 |
| 我会用 PowerShell，愿意自己配置设备、制作或维护任务包 | 看[熟手速览](#熟手速览)，先创建空的安装目录，确认程序装好了，再接入自己的任务包。 |
| 我只想研究调度、识别或界面 | 直接看[运行程序](https://github.com/HS7097/ActingCommand-Runtime)或[监控台](https://github.com/HS7097/ActingCommand-UI)的源码，不需要游戏账号。 |

**不要混装新旧版本。** 本仓 [v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) 下的完整安装器和三款游戏的旧包是历史存档，不能拿来补齐 `0.12`。另一个容易认错的文件是 `acsetup.exe`：它是离线安装向导，需要另备一整套安装文件，不会替你下载缺少的内容。

## 熟手速览

Windows x64，PowerShell。取 [Runtime 预发布](https://github.com/HS7097/ActingCommand-Runtime/releases)同一版的 `actingcommand-runtime-*.zip`、`actingcommand-tools-*.zip` 和 `SHA256SUMS` 放进 `.\release\`。保留两个原包，核对哈希后把 Tools 解压到 `.\tools\`。在它们的上一级目录运行，`AC` 必须为空或尚不存在。

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
```

第一行建好目录和初始配置，不启动后台程序。第二行返回 `runtime_overview_reported` 和 `install`，说明能读到这套安装。**这时没有绑定设备，也没有游戏任务。**

要看界面，另取 [UI 预发布](https://github.com/HS7097/ActingCommand-UI/releases)的 `acui-windows-*.zip`，用该页自己的 `SHA256SUMS` 校验，解压到 `.\ui\`，在同一位置运行：

```powershell
.\ui\acui.exe --root "$PWD\AC" --lang zh
```

已有安装就跳过 `new`，把 `--root` 指向原安装目录。设备、识别模型和升级说明见 [Windows 安装手册](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md)；操作具体版本时以随包的 `INSTALL.md` 为准。

## 它怎样安排一天的任务？

假设你留了 60 点体力给晚上的活动。下午有一个委托可以领取，另一个任务要花 30 点体力，而你只剩 70 点。**如果任务包把 60 设为不可突破的保留线**，程序可以先领委托，把这次消耗推迟。等体力恢复、读数更新后，它再判断一次。

这只是说明规则的例子。某个游戏能读哪些数、能做哪些任务、能不能设置这条线，取决于具体的任务包和配置。

| 你关心的事 | 程序怎么处理 |
|---|---|
| 什么时候该做？ | 可以按时间安排，也可以等画面里的库存、次数或冷却时间满足条件。 |
| 同时有几件事，先做哪个？ | 先排除不满足条件的任务。对可比较的业务任务，结合目标缺口、消耗、产出和预计耗时排序。 |
| 画面和平时不一样怎么办？ | 按任务包核对画面和操作结果。仍无法确认时记录失败，按配置尝试恢复；需要人处理时，可以只暂停受影响的应用。 |
| 没有任务时还要一直开着吗？ | 可按配置关闭空闲应用或停掉模拟器，在下一次任务前再启动。 |
| 怎么知道刚才发生了什么？ | 本机保存执行时间、结果和可用的画面证据。画面有保留期限，较早的记录不一定还有截图。 |

## 第一次打开监控台

1. **找设备。** 左侧一台模拟器或手机算一台设备，设备下面是应用。选中应用，看当前画面和最近读到的资源数量；标着“推算”的数字不是刚从屏幕上读到的。
2. **看日常和目标。** 在「日常任务」看安排，在「目标」告诉程序你还缺什么。可选项由任务包提供。
3. **自己要操作时，先暂停。** 只接手一个应用，就选「暂停这个应用的调度」。要全部暂停，长按「全部暂停」，等界面确认生效。**关掉监控台不等于停止后台任务。**
4. **查一次没跑成的任务。** 打开「排障与账本」，按应用和任务筛选，找到对应时间的记录，看原因和当时留下的画面。多条相似记录折叠在一起时可以展开。

<details>
<summary>窗口能打开，但没有动静，从哪儿查？</summary>

| 你看到的情况 | 先检查什么 |
|---|---|
| 左边一个应用也没有 | 刚建好的安装本来就是空的。若原来有应用，先确认打开的是原来的安装目录，不要再建一套。 |
| 能看到应用，任务却没开始 | 看顶部的后台程序状态、应用是否暂停，再看「日常任务」里的开关。任务已开也可能还没到时间，或在等新的资源读数。 |
| 游戏更新后卡在某个画面 | 记下停在哪一步，对照「排障与账本」里的记录。若页面布局或字样已变，通常需要更新任务包。 |

</details>

## 游戏和设备进度

以下是团队正在测试的内容，**不是当前可下载的游戏清单**。每款游戏只覆盖部分流程；同名游戏的不同区服、语言或新活动页面也可能需要分别适配。

| 游戏 | 正在验证的例子 |
|---|---|
| 明日方舟 | 基建收取、信用商店、资源关卡与库存读取 |
| 碧蓝航线 | 委托、科研、收取石油和资金、连续出击 |
| 蔚蓝档案 | 咖啡厅、制造、关卡扫荡与商店 |
| 少女前线 2：追放 | 补给作战、心智勘测、茶歇与活动兑换 |

- **电脑和模拟器：** 主要在 Windows 11 与 MuMu 上验证。任务包以 `1280×720` 为基准；更大的同宽高比画面可按比例换算，其他比例需要对应的布局规则。
- **手机：** Android 和 iOS 都需要单独连接与配置。能看到画面，不代表这款应用已经能跑完整日常。iOS 已验证部分任务和同机切换应用；手机适配与长时间运行仍在测试。
- **养成与配队：** 已有资源目标和部分估值数据。根据个人练度自动选关、配队并完成整套养成，仍在开发和验证中。

本项目独立开发，不代表游戏运营方。使用前请确认对应游戏和区服允许的使用范围。

## 想了解原理或自己做包？

一个游戏的任务包里写着：如何认出某个页面、在哪些条件下操作、怎样确认操作成功。通用程序负责决定什么时候运行、执行步骤、记录结果。游戏改版后，通常先检查对应的任务包。

```mermaid
flowchart LR
    P["游戏任务包"] --> R["后台程序 Runtime"]
    R <-->|画面与操作| D["模拟器或手机"]
    R --> L["本机账本"]
    R <-->|状态与控制| U["监控台 UI"]
    L -->|记录与证据| U
    T["制作与诊断工具 Lab"] <-->|查询与操作| R
```

<details>
<summary>安装目录、设备和识别模型</summary>

- `AC\runtime\` 放后台程序；`AC\tools\` 放管理工具；`AC\actingd.config.json` 是这套安装的配置。`AC\state\` 默认保存运行状态，和游戏任务包分开。
- 如需启动已配置的后台程序，用 `.\AC\tools\actinglab.exe up`。查看状态用 `.\AC\tools\actinglab.exe status`。在打算新增应用前，先看 `.\AC\tools\actinglab.exe help instance add`，确认游戏、区服和设备参数。监控台的「添加应用」目前还不能提交。
- 使用文字识别或神经网络时，需另备相应的模型和 ONNX Runtime。两个程序的下载包不含这些文件。
- 两个程序各自发布，版本号不必相同。升级前看各自的发版说明和 `BUILD-MANIFEST.json` 中声明的接口。有些升级会改变账本格式，不能直接换回旧程序。

</details>

<details>
<summary>制作任务包、接入 AI 与离线建模</summary>

- **制作任务包：** 用 Lab 记录操作与画面，定义成功条件，检查后试跑，再决定是否加入日常调度。录制、试跑与允许长期执行是三个不同的决定。见[录制说明](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md)和[操作清单](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json)。
- **可选的 AI 助手：** 本地 MCP 服务可让助手查询状态、协助制包或诊断问题。按 [MCP 手册](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md) 放好入口程序后，`.\AC\tools\actinglab.exe --json mcp config --client codex` 只打印配置，不会替你修改客户端。接入外部助手时，它能读到哪些内容、是否传给外部服务，取决于授权和客户端设置。
- **离线建模：** [acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) 是 UI 仓中的独立工具，可估算资源价值和阈值。使用监控台不需要安装 Python。游戏专用模型和数据未公开。

</details>

## 文件和反馈去哪找？

| 入口 | 适合找什么 |
|---|---|
| [本仓](https://github.com/HS7097/ActingCommand) | 项目说明、许可和整体发布。`bundles/` 与 `docs/` 中的早期资料、`skills/` 中的旧版命令请按标注版本阅读。 |
| [Runtime](https://github.com/HS7097/ActingCommand-Runtime) · [下载](https://github.com/HS7097/ActingCommand-Runtime/releases) | 后台程序、设备连接、任务调度、录制和诊断工具。 |
| [UI](https://github.com/HS7097/ActingCommand-UI) · [下载](https://github.com/HS7097/ActingCommand-UI/releases) | Windows 监控台和离线安装向导。 |
| 游戏资源与模型 | 独立维护，当前未公开。重装程序不会补上任务包。 |

**遇到问题，能说清“在哪一步看不懂”就可以反馈。** 请在[项目 Issues](https://github.com/HS7097/ActingCommand/issues) 写下所用版本、你做了什么、原本希望看到什么、实际出现了什么。截图请先遮住账号、设备编号和私人路径，不要上传整份本机配置或账本。

## 许可与致谢

本仓和 Runtime 使用 [AGPL-3.0-only](LICENSE)，UI 使用 [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE)。明日方舟任务包使用了来自 MaaAssistantArknights 的界面模板图（AGPL-3.0-only）。游戏名称和素材归相应权利人所有。详见[许可策略](LICENSE_POLICY.md)和[第三方声明](NOTICE.md)。
