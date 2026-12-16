<p align="right">🌐 <b>English</b> · <a href="./README.zh-CN.md">简体中文</a></p>

# <img src="docs/assets/readme/actingcommand-icon.png" width="42" alt=""> ActingCommand

**Multi-instance mobile game automation for Windows x64.** A resident Rust runtime schedules tasks from declarative game packs, resource constraints and expected returns. Execution uses on-screen observations. Routine runs are local and require no language model.

<div align="center">

**Chief Executive Officer & Chairman** — HS7097<br/>
**Chief Technology Officer & Chief Architect** — Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5<br/>
**Board Secretary & Chief Audit Officer** — Claude Opus 5.5 · GPT‑6.3 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini‑4 Neon<br/>
**Principal Engineer** — GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5<br/>
**Director of Fleet Operations** — Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra<br/>
**Fleet Supervisor** — GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017<br/>
**Business Operations Lead** — Gemini‑4 Carbon · Gemini‑4 Argon · Gemini‑4 Neon · Gemini‑4 Hydrogen

</div>

[Runtime](https://github.com/HS7097/ActingCommand-Runtime) · [UI](https://github.com/HS7097/ActingCommand-UI) · [Scheduling](#scheduling) · [Standard packs](#standard-packs) · [Lab and MCP](#lab-and-mcp) · [Issues](https://github.com/HS7097/ActingCommand/issues)

## Distribution and deployment

The `0.12` series is in pre-release. Runtime, UI and standard packs ship independently. Public artifacts exclude the four game packs, game-specific valuation data and the complete offline installation set. The installation layout, ledger and packs in the archived [v0.11.4 release](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) are incompatible with `0.12`.

| Source | Artifact | Entry points |
|---|---|---|
| [Runtime Releases](https://github.com/HS7097/ActingCommand-Runtime/releases) | `actingcommand-runtime-<sha>.zip` | `actingcommand-actingd.exe` · Scheduling, execution, recovery and ledger |
| Same Runtime release | `actingcommand-tools-<sha>.zip` | `actinglab.exe` · CLI; `actinglab-mcp.exe` · MCP; `actingwatch.exe` · Watchdog |
| [UI Releases](https://github.com/HS7097/ActingCommand-UI/releases) | `acui-windows-<sha>.zip` | `acui.exe` · Slint console; `acsetup.exe` · Offline wizard |

**Single-root deployment / PowerShell.** `.\release\` holds the original Runtime and Tools ZIPs and `SHA256SUMS` from one release. `.\tools\` and `.\ui\` contain the verified, extracted Tools and UI artifacts. The target `.\AC\` must be absent or empty.

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
.\ui\acui.exe --root "$PWD\AC" --lang en
```

`new` initializes configuration and state without starting `actingd` or binding instances. Omit it for an existing installation. `--root` points to the directory containing `actingd.config.json`. `acsetup` consumes a preassembled installation set and fetches nothing from Releases.

Compatibility follows the interface revisions in each `BUILD-MANIFEST.json`, particularly `ledger`, `runtime-client`, `actingd-config` and `package`. Some ledger upgrades are irreversible. Check the target build's `INSTALL.md` and [release notes](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/RELEASE-NOTES.md) before deployment.

## Architecture

```mermaid
flowchart LR
    P["Standard pack · rules and visual assets"] --> R["actingd · scheduling and execution"]
    D["Emulator / mobile device"] -->|Frames| R
    R -->|Input| D
    R --> L["SQLite ledger and evidence index"]
    R <-->|Status and controls| U["acui · console"]
    L -->|Offline reads| U
    T["Lab · CLI / MCP"] <-->|Queries and operations| R
```

- **Runtime** tracks observations, task history, resource budgets and device occupancy per instance. Device groups coordinate foreground switches and execution order when applications share a physical device. Idle policies can close applications or stop emulators and schedule a wake before the next run.
- **Visual execution** checks entry conditions, target regions and post-action screens against pack declarations. Targets include templates, colours, OCR, ONNX inference, composite predicates and numeric comparisons. Deploy models and ONNX Runtime separately for OCR and neural inference.
- **Recovery and isolation** use outcome codes and instance configuration to select retries, recovery steps or suspension. An instance fault can be isolated locally. Errors in shared components such as configuration and the ledger retain their own severity.
- **Console** controls scheduling through Runtime, displays live frames and resource pools, and edits goals. Ledger queries filter by application, task and time. Evidence frames are indexed by content digest and expire independently of events. Exiting the console leaves background scheduling active.

[Runtime interface](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/runtime-interface.md) · [Device groups](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/device-group.md) · [Vision models](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/vision-model-folders.md) · [Console reference](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.md)

## Scheduling

Each evaluation projects clock slots, instance facts, previous outcomes and pool readings into a single decision. A matching trigger creates a candidate. Pauses, device leases, dependencies, run budgets and resource constraints can still prevent dispatch.

**Within an instance.** Candidates subject to valuation in the same tier rank by descending net benefit per expected duration, `B / E`. `B` accounts for goal deficits, production value and consumption cost. `E` is expected runtime. The scheduler compares two positive candidates using `B₁ × E₂` and `B₂ × E₁` to avoid floating-point ordering errors. The regular valuation path defers candidates with unknown or nonpositive benefit and records the reason.

**Across instances.** Each game has its own unit of value. Business tasks compete by instance turn rather than by comparing raw weights across games. Maintenance, dependent tasks and spending at capacity follow separate rules.

**Resource pools.** Pools with watermarks satisfy `0 ≤ hard_line < stop_line ≤ trigger_line ≤ capacity`. For example, a pool may trigger spending at 110 stamina, stop at 60 and enforce a hard floor of 30. Once triggered, the scheduler can allocate multiple runs subject to that floor. The calculation accounts for dispatched consumption that the reading does not yet reflect.

[Scheduling contract](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/scheduling/README.md) · [Fact store](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/instance-fact-store.md) · [Suspension policy](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/policy-suspension.md)

## Standard packs

Game data lives outside the programs. Each game's standard pack contains task packages, resource declarations and scheduling rules. Multiple rules may reference one package with distinct values for different contexts.

| Declaration | Responsibility |
|---|---|
| [`pack-catalog.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/pack-catalog.md) | Display names, groups, consumption, production, value provenance and per-rule variants. Participates in schedule composition with `catalog_business` enabled. |
| [`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-schedule.md) | Trigger predicates, dependencies, pools, budgets, failure handling and held packages. |
| [`goals.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-goals.md) | Editable goals and variables surfaced in the console. User settings are scoped to an application. |
| `control.json` and task assets | Entry conditions, recognition regions, actions, postconditions, readings and outcomes. |
| `bundle.json` | Standard pack build provenance and content inventory. |

**Internal integration coverage.** The following workflows are under test. Coverage varies by server, language, screen layout and client version.

| Game | Scenarios |
|---|---|
| Arknights | Base collection, credit shop, resource stages and inventory readings |
| Azur Lane | Commissions, research, resource collection and repeat sorties |
| Blue Archive | Café, crafting, stage sweeps and shops |
| Girls' Frontline 2: Exilium | Supply Missions, Neural Survey, tea breaks and event exchanges |

The primary test environment is Windows 11 with MuMu. Packs use `1280×720` reference coordinates. Larger frames of the same aspect ratio scale proportionally; other ratios require explicit layout rules. Android and iOS handsets use separate device bindings, capture and input backends. Application rotation has been exercised on iOS. Long-running handset schedules remain under validation.

[acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) is a standalone Python 3.13 tool for offline economic planning, resource pricing, threshold export and binding checks. Game-specific character, equipment and scenario models are maintained separately. Valuation, configuration binding and live scheduling are distinct stages. Routine execution does not require the Python solver.

## Lab and MCP

`actinglab` and `actinglab-mcp` share an [operation table](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json). Use `actinglab help <command>` for the installed build's command surface.

| Scope | Operations |
|---|---|
| Instance lifecycle | `instance add`, `up`, `status`, `down` |
| Diagnostics | `schedule` reports candidates and deferral reasons from the latest evaluation; `diagnose` summarizes failures over a time window. |
| Recording | `record start`, `record mark`; `record archive` preserves material, while `record stop` generates a task package. |
| Pack maintenance | `standard-pack` subcommands: `adopt`, `check`, `compose`, `trial`, `build`. Use `place` for deployment. |

[Recording and trials](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md) are separate from scheduled execution. Verify the recording's pause ownership, the trial scope and the resulting schedule state independently.

MCP uses local stdio. Once the G2 entry is in place per the [MCP manual](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md), `.\AC\tools\actinglab.exe --json mcp config --client codex` emits a registration snippet without writing client configuration. `--list` filters `tools/list` only; it does not restrict invocation. The external client's configuration determines how it handles frames and records.

## Maintenance and reporting

- [Runtime reference](https://github.com/HS7097/ActingCommand-Runtime/blob/main/REFERENCE.md) · [Windows deployment](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md) · [Outcome index](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/outcome-codes/index/README.md)
- [Console reference](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.md) · [Modelling tool](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md)
- Archived artifacts in `bundles/` and `docs/` and older commands in `skills/` apply to their documented versions.
- [Issue reports](https://github.com/HS7097/ActingCommand/issues) should include component versions or commits, OS and backend, reproduction conditions, expected behaviour, actual outcome codes and minimal redacted evidence. Exclude full configurations, ledgers and account data.

## Licensing and credits

This repository and Runtime use [AGPL-3.0-only](LICENSE). The UI uses [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE). The Arknights pack includes interface templates from MaaAssistantArknights (AGPL-3.0-only). Game names and assets belong to their respective rights holders. See the [license policy](LICENSE_POLICY.md) and [third-party notices](NOTICE.md). ActingCommand is independent of the publishers. Use is subject to the applicable game and server rules.
