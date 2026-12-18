<p align="right"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

<div align="center">

<img src="docs/assets/readme/actingcommand-icon.png" width="76" alt="ActingCommand">

<h1>ActingCommand</h1>

<p><strong>Multi-instance mobile game automation for Windows x64</strong><br/>Declarative standard packs · Resident Rust scheduler · Vision-driven execution · Local routine runs without an LLM</p>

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
  <a href="#distribution-and-deployment">Deployment</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#scheduling">Scheduling</a> ·
  <a href="#standard-packs">Standard packs</a> ·
  <a href="#lab-and-mcp">Lab and MCP</a> ·
  <a href="https://github.com/HS7097/ActingCommand/issues">Issues</a>
</p>

</div>

---

> [!IMPORTANT]
> The `0.12` series is in pre-release. Runtime, UI and standard packs ship independently. Public artifacts **exclude** the four game packs, game-specific valuation data and the complete offline installation set. The installation layout, ledger and packs in the archived [v0.11.4 release](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) are incompatible with `0.12`.

## Distribution and deployment

| Source | Artifact | Entry points and scope |
|---|---|---|
| [Runtime Releases](https://github.com/HS7097/ActingCommand-Runtime/releases) | `actingcommand-runtime-<sha>.zip` | `actingcommand-actingd.exe` · Scheduling, visual execution, recovery and ledger writer |
| Same Runtime release | `actingcommand-tools-<sha>.zip` | `actinglab.exe` · CLI; `actinglab-mcp.exe` · stdio MCP; `actingwatch.exe` · Watchdog |
| [UI Releases](https://github.com/HS7097/ActingCommand-UI/releases) | `acui-windows-<sha>.zip` | `acui.exe` · Native Slint console; `acsetup.exe` · Offline setup wizard |

### Single-root deployment (PowerShell)

Directory layout: `.\release\` holds the original Runtime and Tools ZIPs plus `SHA256SUMS` from one release; `.\tools\` and `.\ui\` hold the verified, extracted Tools and UI artifacts; `.\AC\` must be absent or empty.

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
.\ui\acui.exe --root "$PWD\AC" --lang en
```

- `new` initializes configuration and state without starting `actingd` or binding instances; omit it for an existing installation.
- `--root` targets the directory containing `actingd.config.json`.
- `acsetup` consumes a preassembled offline installation set and fetches nothing from Releases.

> [!WARNING]
> Compatibility follows the interface revisions declared in each `BUILD-MANIFEST.json` — notably `ledger`, `runtime-client`, `actingd-config` and `package` — rather than matching version numbers. Some ledger upgrades are **one-way and irreversible**; check the target build's `INSTALL.md` and [release notes](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/RELEASE-NOTES.md) before deployment.

## Architecture

```mermaid
flowchart TB
    subgraph Declarative["Declarative & Offline Modelling Plane"]
        P["Standard pack · catalog / schedule / goals / control"]
        M["acmodel (Python 3.13) · Offline valuation & threshold export"]
        M -.->|Config binding| P
    end

    subgraph Core["Resident Runtime & Persistence Plane"]
        R["actingd (Rust) · Scheduling / visual execution / recovery"]
        L[("SQLite ledger · Event stream & evidence digest index")]
        R --> L
    end

    subgraph Execution["Device Execution Plane"]
        D["Windows emulators / Android & iOS handsets"]
    end

    subgraph Control["Control & Observability Plane"]
        U["acui (Slint) · Live frames / pools / goals"]
        T["Lab · actinglab (CLI) & actinglab-mcp (stdio)"]
    end

    P --> R
    D -->|Frame capture| R
    R -->|Input injection| D
    R <-->|Status & scheduling controls| U
    L -->|Online / offline reads| U
    T <-->|Diagnostics / recording / ops| R
```

- **Runtime** tracks observations, task history, resource budgets and device occupancy per instance. Device groups coordinate foreground switches and execution order when applications share a physical device. Idle policies can close applications or stop emulators and schedule a wake before the next run.
- **Visual execution** verifies entry conditions, target regions and post-action screens against pack declarations, supporting templates, colours, OCR, ONNX inference, composite predicates and numeric comparisons. Models and ONNX Runtime for OCR and neural inference are deployed separately. Linear task packages also support sandboxed external-runner steps over the `external-proxy` protocol when delegating specialized flows.
- **Recovery and isolation** select retries, recovery flows or suspension from outcome codes and instance configuration. Instance faults can be isolated locally; errors in shared components such as configuration and the ledger retain their own severity.
- **Console** manages scheduling through Runtime, displays live frames and resource pools, registers emulator applications and edits goals. Ledger queries filter by application, task and time window; evidence frames are indexed by content digest and expire independently of events. Exiting the console leaves background scheduling active.

> **Contracts & References**: [Runtime interface](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/runtime-interface.md) · [Device groups](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/device-group.md) · [Vision models](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/vision-model-folders.md) · [Console reference](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.md)

## Scheduling

Each evaluation projects clock slots, instance facts, previous outcomes and pool readings into a single decision. A matching trigger produces a candidate; pauses, device leases, dependencies, run budgets and resource constraints can still prevent dispatch.

### Within an instance

Candidates subject to valuation within the same tier rank by descending net benefit per expected duration $B / E$, where $B$ incorporates goal deficits, production value and consumption cost, and $E$ is expected runtime. Two positive candidates are compared via cross-multiplication to eliminate floating-point ordering drift:

$$B_1 \times E_2 \;\text{ vs }\; B_2 \times E_1$$

Under the regular valuation path, candidates with unknown or nonpositive benefit are deferred with an explicit reason.

### Across instances

Each game maintains its own valuation unit. Business tasks compete by instance turn rather than comparing raw weights across games. Maintenance, chained dependents and spending at capacity follow separate rules.

### Resource pool watermarks

Pools with watermark constraints enforce the invariant:

$$0 \le \text{hard\_line} < \text{stop\_line} \le \text{trigger\_line} \le \text{capacity}$$

For example, a stamina pool configured with trigger `110`, stop `60` and hard floor `30` can allocate multiple consecutive runs once triggered while still obeying the hard floor per run. Evaluation also deducts dispatched consumption not yet reflected in on-screen readings.

> **Contracts & References**: [Scheduling contract](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/scheduling/README.md) · [Fact store](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/instance-fact-store.md) · [Suspension policy](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/policy-suspension.md)

## Standard packs

Game data lives outside the binaries. Each game's standard pack combines task packages, resource declarations and scheduling rules. Multiple rules may reference one package with context-specific business values.

### Declarations

| File | Responsibility |
|---|---|
| [`pack-catalog.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/pack-catalog.md) | Display names, groups, consumption, production, value provenance and per-rule variants; participates in schedule composition when `catalog_business` is enabled |
| [`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-schedule.md) | Trigger predicates, dependencies, resource pools, budgets, failure handling and held packages |
| [`goals.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/standard-pack-goals.md) | Editable goals and variables exposed in the console, scoped per application |
| `control.json` and task assets | Entry conditions, recognition regions, actions, postconditions, readings and outcomes |
| `bundle.json` | Standard pack build provenance and content inventory |

### Internal integration coverage and environment

The following workflows are under staged integration testing; coverage varies by server, language, screen layout and client version:

| Game | Scenarios |
|---|---|
| Arknights | Base collection, credit shop, resource stages and inventory readings |
| Azur Lane | Commissions, research, resource collection and repeat sorties |
| Blue Archive | Café, crafting, stage sweeps and shops |
| Girls' Frontline 2: Exilium | Supply Missions, Neural Survey, tea breaks and event exchanges |

The primary test environment is Windows 11 with MuMu. Packs use `1280×720` reference coordinates; larger frames of the same aspect ratio scale proportionally, while other ratios use explicit display layout rules and anchored targets (`display_anchor`). Android and iOS handsets configure separate device bindings, capture and input backends (including the Android handset backend `acipb` and iOS bridge `acib`). Multi-application rotation has been exercised on iOS; long-running handset schedules remain under validation.

### Offline modelling

[acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) is a standalone Python 3.13 tool for offline economic planning, resource pricing, threshold export and binding checks. Game-specific character, equipment and scenario models are maintained separately. Valuation, configuration binding and live scheduling are distinct stages; routine execution does not require the Python solver.

## Lab and MCP

`actinglab` and `actinglab-mcp` share one [operation table](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json). Use `actinglab help <command>` for the installed build's exact command surface.

| Scope | Operations |
|---|---|
| Instance lifecycle | `instance add`, `up`, `status`, `down` |
| Diagnostics | `schedule` reports candidates and deferral reasons from the latest evaluation; `diagnose` summarizes failures over a time window |
| Recording | `record start`, `record mark`; `record archive` preserves material, while `record stop` generates a task package |
| Pack maintenance | `standard-pack` subcommands: `adopt`, `check`, `compose`, `trial`, `build`; use `place` for deployment |

[Recording and trials](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md) are isolated from scheduled execution. Verify recording pause ownership, trial scope and resulting schedule state independently.

MCP runs over local stdio. After deploying `actinglab-mcp` per the [MCP manual](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md), `.\AC\tools\actinglab.exe --json mcp config --client codex` prints a registration snippet without modifying client configuration. `--list` filters `tools/list` enumeration only and is not an authorization boundary; handling of captured frames and records depends on the external client's configuration.

## Maintenance and reporting

- **References**: [Runtime reference](https://github.com/HS7097/ActingCommand-Runtime/blob/main/REFERENCE.md) · [Windows deployment](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md) · [Outcome index](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/outcome-codes/index/README.md) · [Console reference](https://github.com/HS7097/ActingCommand-UI/blob/main/REFERENCE.md) · [Modelling tool](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md)
- **Archived paths**: Early artifacts under `bundles/` and `docs/` and older commands under `skills/` apply only to their documented versions.
- **Issue reports**: File via [Issues](https://github.com/HS7097/ActingCommand/issues) with component versions or commit SHAs, OS and backend, reproduction steps, expected behaviour, actual outcome codes and minimal redacted evidence. Never post full configurations, ledgers or account data.

## Project roster

| Role | Member / Models |
|---|---|
| Chief Executive Officer & Chairman | HS7097 |
| Chief Technology Officer & Chief Architect | Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5 |
| Board Secretary & Chief Audit Officer | Claude Opus 5.5 · GPT‑6.3 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini‑4 Neon |
| Principal Engineer | GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5 |
| Director of Fleet Operations | Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra |
| Fleet Supervisor | GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017 |
| Business Operations Lead | Gemini‑4 Carbon · Gemini‑4 Argon · Gemini‑4 Neon · Gemini‑4 Hydrogen |

## Licensing and credits

This repository and Runtime use [AGPL-3.0-only](LICENSE); the UI uses [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE). The Arknights pack includes interface templates from MaaAssistantArknights (AGPL-3.0-only). Game names and assets belong to their respective rights holders. See the [license policy](LICENSE_POLICY.md) and [third-party notices](NOTICE.md). ActingCommand is developed independently; use is subject to the applicable game and server rules.
