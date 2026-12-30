<p align="right"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

<div align="center">

<img src="docs/assets/readme/actingcommand-icon.png" width="76" alt="ActingCommand">

<h1>ActingCommand</h1>

<p><strong>Multi-instance mobile game automation for Windows x64</strong><br/>Declarative standard packs · Resident Rust scheduler · Vision-driven execution · Routine runs without an LLM</p>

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
  <a href="#components-and-interfaces">Components</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#standard-packs">Standard packs</a> ·
  <a href="#lab-and-diagnostics">Lab and diagnostics</a> ·
  <a href="https://github.com/HS7097/ActingCommand/issues">Issues</a>
</p>

</div>

---

## Components and interfaces

The 0.12 components ship independently as **pre-releases**. Public assets exclude game packs, game-specific valuations and the offline install set.

| Release | Assets | Entry points |
|---|---|---|
| [Runtime v0.12.202](https://github.com/HS7097/ActingCommand-Runtime/releases/tag/v0.12.202) | `actingcommand-runtime-<sha>.zip` + `actingcommand-tools-<sha>.zip` · same commit | `actingcommand-actingd.exe` · Lab CLI/MCP · ledger reader · watchdog · device bridges |
| [UI v0.12.94](https://github.com/HS7097/ActingCommand-UI/releases/tag/v0.12.94) | `acui-windows-<sha>.zip` | `acui.exe` · `acsetup.exe` requires a local `install-set.json` and its payloads; no downloads |
| [Umbrella v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) | `acsetup-full-v0.11.4.exe` · three game bundles | Legacy only. Layout, ledger and packs are incompatible with 0.12. |

**[Interface contract](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/component-interfaces.md).** UI v0.12.94 pins Runtime v0.12.198. On a single root, [v0.12.202](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/distribution/windows/component-interfaces.json) and [v0.12.94](https://github.com/HS7097/ActingCommand-UI/blob/v0.12.94/component-interfaces.json) share `actingd-config` 5–77 and `runtime-client` 18–45. UI reads `ledger` 21 and `runtime-outcomes` 1. Runtime accepts `package` 3–59 and rejects A/B roots and slots. Ledger upgrades can be irreversible.

[UI after v0.12.94](https://github.com/HS7097/ActingCommand-UI/compare/v0.12.94...a976b05958536902bb723eff3475c57cacb2d33a) (unreleased): A/B selection removed, runner attachment at registration, per-application MAA directories in the wizard. v0.12.94 manages runners on existing applications.

### Deployment

Verify each release's `SHA256SUMS` and `BUILD-MANIFEST.json`. `.\release\` = original Runtime and Tools ZIPs + sums; `.\tools\` and `.\ui\` = extracted payloads. Without `release-facts.json`, `new` reports `release_unconfirmed` for release provenance.

```powershell
# New/empty root only. No packs, bindings or running daemon.
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
```

[Lab installer](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/install-cli.md): `place` · [`vision check`](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/vision-model-folders.md) (models and ONNX Runtime supplied separately) · `instance add` (`instance.added` pause; after `up`, `resume <alias>` per instance) · `check-config`. Exiting `acui` leaves `actingd` running; `down` requests formal shutdown.

```powershell
# Existing configured root. Skip up if already running.
.\AC\tools\actinglab.exe up
.\ui\acui.exe --root "$PWD\AC" --lang en
```

## Architecture

```mermaid
flowchart TB
    M["acmodel · Python 3.13"] -.->|Offline bindings| P["Standard pack"]
    P --> R["actingd · Rust scheduler and execution kernel"]
    U["acui · Slint"] <-->|Controls and live queries| R
    T["Lab · CLI / stdio MCP"] <-->|Operations and diagnostics| R
    R <-->|Frames and input| D["MuMu / Android / iOS"]
    R --> L[("SQLite ledger · events and evidence index")]
    L -->|Offline reads| U
```

- **[Scheduling](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/scheduling/README.md):** clocks, facts and outcomes → dependencies, budgets and leases → dispatch. Ordinary valued tasks rank by net benefit / expected duration within a tier and application; cross-application dispatch uses turns. Pools account for in-flight spend and bookings. V2 pools with declared watermarks satisfy `0 ≤ hard_line < stop_line ≤ trigger_line ≤ capacity`; `trigger_line` defaults to `capacity`.
- **Console:** scheduling controls, per-application goals, pool balances, quiet hours, idle/standby policy, live frames and read-only ledger queries.
- **Execution:** templates, colour, OCR and ONNX → navigation, actions and postconditions → recovery or suspension on failure. [External steps](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/external-proxy.md) support delegated and proxied device access.
- **[Devices](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/device-binding.md):** Windows 11 + MuMu (primary; Nemu touch requires Nemu capture), Android USB (ADB, scrcpy, optional `acipb` via InputBridge), iOS (Lab binds the phone; Runtime operates it through `acib`). For phones, the released wizard supports Android connection and viewing only. Runtime serializes foreground applications under one lease per shared device. Long-running handset schedules remain under validation.
- **[Display](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/display-adapter.md):** shared recognition/input map, typically `1280×720`, scale ≥ 1. Wide displays and safe areas require layout rules and target anchors.

## Standard packs

- [Bundle](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/package-reference.md): `bundle.json` indexes content; `interfaces.json` specifies revisions. `applications.json` and `maintenance.json` bind servers and roles; `control.json` and assets define tasks. `pack-catalog.json` supplies per-rule business values under `catalog_business`. [`schedule.json`](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/standard-pack-schedule.md) defines dispatch; `goals.json` exposes per-application targets.
- `place <bundle.zip> --plan` previews changes. Applying changes requires `--authorization <reference>` plus one `--enables <package_id>` per `enters` item. A [trial](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/standard-pack-trial.md) does not enable scheduling.
- [`acmodel`](https://github.com/HS7097/ActingCommand-UI/blob/main/model/README.md) (UI source): offline economy optimisation, prices, thresholds and binding checks. No Python dependency in dispatch.
- Internal scenarios vary by server and build: Arknights (base, credit shop), Azur Lane (commissions, sorties), Blue Archive (café, sweeps), Girls' Frontline 2: Exilium (Supply Missions, Neural Survey).

## Lab and diagnostics

| [Operation table](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/lab-operations.json) | `actinglab help <command words>` |
|---|---|
| [Recording](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/lab-recording.md) and authoring | `record start` → `record mark` → `record stop` or `record archive` · `standard-pack` subcommands: `adopt`, `check`, `compose`, `ready`, `build` |
| [stdio MCP](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/apps/actinglab-mcp/MANUAL.md) | With MCP installed, copy `tools\actingcommand-mcp-entry-g2.exe` into `mcp-entry\g2\` once. `actinglab --json mcp config --client codex` prints a snippet. `--list` filters `tools/list` enumeration only. |
| [Run evidence](https://github.com/HS7097/ActingCommand-Runtime/blob/v0.12.202/contracts/problem-report.md) | `status` · `schedule` · `diagnose --since 24h` · `run evidence <id>` · `report export`. Report versions, backend, outcome codes and redacted evidence only. |
| Ledger copy | `.\ui\acui.exe --state-root "$PWD\state-copy" --source offline`. Live view uses shared memory; retained frames expire independently of events. |

## Licensing and credits

This repository and Runtime use [AGPL-3.0-only](LICENSE); the UI uses [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE). The Arknights pack includes interface templates from MaaAssistantArknights (AGPL-3.0-only). Game names and assets belong to their respective rights holders. See the [license policy](LICENSE_POLICY.md) and [third-party notices](NOTICE.md). ActingCommand is developed independently; use is subject to the applicable game and server rules.

## Project roster

Models are listed newest first within each role, by release date.

| Role | Member / Models |
|---|---|
| Chief Executive Officer & Chairman | HS7097 |
| Chief Technology Officer & Chief Architect | GPT‑6.3 Astra · Claude Fable 5.2 · Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5 |
| Board Secretary & Chief Audit Officer | GPT‑6.3 Astra · Gemini‑4 Neon · Claude Fable 5.2 · Claude Opus 5.5 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 |
| Principal Engineer | Claude Opus 5.6 · GPT‑6.3 Astra · Claude Opus 5.5 · GPT‑6 Astra · GPT‑5.6 Sol · GPT‑5.5 |
| Director of Fleet Operations | Gemini‑4 Neon · Gemini‑4 Carbon · GPT‑6 Astra |
| Fleet Supervisor | DeepSeek V4.1 Flash 1017 · GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak |
| Business Operations Lead | Gemini‑4 Neon · Gemini‑4 Hydrogen · Gemini‑4 Carbon · Gemini‑4 Argon |
