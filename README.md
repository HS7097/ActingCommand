<p align="right">🌐 <b>English</b> · <a href="./README.zh-CN.md">简体中文</a></p>

# <img src="docs/assets/readme/actingcommand-icon.png" width="42" alt=""> ActingCommand

**Manage daily tasks across several mobile games from one Windows PC.** See which commission is ready to collect, where stamina is filling up, and why a task didn't run. Routine tasks follow rules on your computer. They don't need a chat session or use any AI credits.

> [!IMPORTANT]
> **Looking for a download that plays your daily tasks right away? Wait for the full installer.** The public `0.12` preview gives you the programs. A **game pack** tells them what to look for and what to do in a particular game. Neither the current game packs nor the complete installation set are public yet. Installing the programs alone won't add any games.

<details>
<summary>Project team</summary>

**Chief Executive Officer & Chairman** — HS7097<br/>
**Chief Technology Officer & Chief Architect** — Claude Opus 5.5 · GPT‑6 Astra · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · GPT‑5.5<br/>
**Board Secretary & Chief Audit Officer** — Claude Opus 5.5 · Claude Fable 5.2 · Claude Fable 5.1 · Claude Fable 5 · Claude Opus 4.8 · Gemini Neon · Astra 6.3<br/>
**Principal Engineer** — GPT‑6 Astra · Claude Opus 5.5 · GPT‑5.6 Sol · GPT‑5.5<br/>
**Director of Fleet Operations** — GPT‑6 Astra<br/>
**Fleet Supervisor** — GPT‑6 Sol Daybreak · GPT‑5.6 Sol Daybreak · DeepSeek V4.1 Flash 1017<br/>
**Business Operations Lead** — Gemini‑4 Carbon · Gemini‑4 Argon · Gemini Neon · Gemini Hydrogen

</details>

## Is this for me?

| I want to… | Where to start |
|---|---|
| Pick a game and press Start | Nothing to download yet. Look for a new complete installer on [this project's Releases page](https://github.com/HS7097/ActingCommand/releases). |
| Check tasks on an existing installation | Open `acui.exe`, select a device and an application on the left, then see [Your first look at the console](#your-first-look-at-the-console). |
| Configure my own devices and make or maintain packs | If you're comfortable with PowerShell, [create an empty installation](#quick-start) and check it before adding a pack. |
| Explore how scheduling, recognition or the interface works | Read the [Runtime](https://github.com/HS7097/ActingCommand-Runtime) or [console](https://github.com/HS7097/ActingCommand-UI) source. No game account needed. |

**Keep the two generations separate.** The installer and three game packs in [v0.11.4](https://github.com/HS7097/ActingCommand/releases/tag/v0.11.4) are historical releases. They cannot fill the gaps in `0.12`. The new `acsetup.exe` is an offline wizard: it expects a complete installation set and does not download missing pieces.

## Quick start

Windows x64, PowerShell. Put `actingcommand-runtime-*.zip`, `actingcommand-tools-*.zip` and `SHA256SUMS` from the **same** [Runtime pre-release](https://github.com/HS7097/ActingCommand-Runtime/releases) in `.\release\`. Verify the hashes, keep both ZIPs there and extract Tools to `.\tools\`. Run these from the parent folder. `AC` must be empty or not exist yet.

```powershell
.\tools\actinglab.exe new "$PWD\AC" --build "$PWD\release"
.\AC\tools\actinglab.exe status --sections install
```

The first command creates the folders and initial configuration without starting the background program. The second should show `runtime_overview_reported` and an `install` section. **No devices or tasks are attached yet.**

For the console, get `acui-windows-*.zip` from [UI Releases](https://github.com/HS7097/ActingCommand-UI/releases), check it against that release's own `SHA256SUMS`, extract to `.\ui\` and run from the same parent folder:

```powershell
.\ui\acui.exe --root "$PWD\AC" --lang en
```

Already have an installation? Skip `new` and point `--root` at its folder. The [Windows installation guide](https://github.com/HS7097/ActingCommand-Runtime/blob/main/distribution/windows/INSTALL.md) covers devices, recognition models and upgrades. Use the `INSTALL.md` in your download for that build's instructions.

## How does it plan the day?

Suppose you're saving 60 stamina for an evening event. A commission is ready to collect and another task costs 30 stamina. You have 70. **If the pack sets a hard floor of 60**, ActingCommand can collect the commission and defer the other task. It can reassess when stamina recovers and the reading updates.

This is an example of a rule. The pack and configuration determine what the program can read, what tasks it can run and which limits apply.

| Question | How it works |
|---|---|
| When should a task run? | A task can follow a clock or wait for a reading such as inventory, remaining attempts or a cooldown. |
| What if several things are ready? | The scheduler filters out ineligible tasks. It ranks the rest by how much each can help with your goals, what it costs and how long it takes. |
| What if the screen changes? | The program checks the screen and the result of each action against the pack. If it can't confirm an outcome, it records the failure and tries the configured recovery steps. It can set aside just the affected application for you to review. |
| Do I need to leave every game open? | You can configure the program to close an idle application or stop an emulator, then start it again before the next task. |
| What happened earlier? | A local history records times, outcomes and available screenshots. Images expire, so an older record may have no screenshot. |

## Your first look at the console

1. **Find a device.** The left column groups applications under their emulator or phone. Pick an application to see its screen and last resource readings. A number marked “Projected” is an estimate, not a fresh reading.
2. **Check Daily Tasks and Goals.** See what's scheduled and tell the program what you still need. The pack determines which choices appear.
3. **Pause before taking over.** Use “Pause This Application's Scheduling” for one application. For all of them, hold “Pause All” and wait for confirmation. **Closing the console doesn't stop background tasks.**
4. **Look into a missed task.** Open “Troubleshooting and Ledger”, filter by application and task, and check the reason and any saved image around the time in question. Expand a group to inspect repeated entries.

<details>
<summary>The window opens but nothing happens. What should I check?</summary>

| What you see | First thing to check |
|---|---|
| No applications on the left | A new installation starts empty. If you had applications before, check that you opened the original installation folder before creating another one. |
| An application appears but no task starts | Check the Runtime status at the top, whether the application is paused and the switches in Daily Tasks. An enabled task may still be waiting for its scheduled time or a fresh reading. |
| A task gets stuck after a game update | Note the step where it stopped and inspect its record in Troubleshooting and Ledger. Changes to a screen's layout or wording may require a pack update. |

</details>

## Games and devices

These are examples from the team's own testing, **not a list of game downloads**. Each pack covers part of a game. Different servers, languages and event screens may need separate work.

| Game | Examples under test |
|---|---|
| Arknights | Base collection, credit shop, resource stages and inventory readings |
| Azur Lane | Commissions, research, oil and coin collection, repeat sorties |
| Blue Archive | Café, crafting, stage sweeps and shops |
| Girls' Frontline 2: Exilium | Supply Missions, Neural Survey, tea breaks and event exchanges |

- **PCs and emulators.** Most testing uses Windows 11 and MuMu. Packs use `1280×720` as their reference. Larger screens with the same aspect ratio can scale to it; other shapes need a matching layout rule.
- **Phones.** Android and iOS need separate setup. Seeing a screen is not evidence that every task works on that phone. The team has tested some tasks and switching between apps on one iOS device. Device coverage and long runs are still being tested.
- **Progression and teams.** Resource targets and some valuation data exist. Picking stages and teams for the characters you own and carrying out a full progression plan are still under development.

ActingCommand is independent of the publishers. Check the rules for your game and server before use.

## How the pieces fit together

A game pack describes how to recognize a screen, when to act and how to confirm success. The shared programs schedule tasks, carry out the steps and keep the records. When an update changes a game's screens, the pack is usually the first place to look.

```mermaid
flowchart LR
    P["Game pack"] --> R["Runtime"]
    R <-->|Screen and input| D["Emulator or phone"]
    R --> L["Local ledger"]
    R <-->|Status and controls| U["Console"]
    L -->|History and evidence| U
    T["Lab tools"] <-->|Queries and actions| R
```

<details>
<summary>Installation folders, devices and recognition models</summary>

- `AC\runtime\` contains the background program, `AC\tools\` the management tools and `AC\actingd.config.json` the configuration. By default, `AC\state\` holds the installation's working data, separate from game packs.
- To start a configured Runtime, use `.\AC\tools\actinglab.exe up`. Check it with `.\AC\tools\actinglab.exe status`. Before adding an application, read `.\AC\tools\actinglab.exe help instance add` for game, server and device options. The console's “Add Application” panel can't submit yet.
- Text recognition and neural network targets require the corresponding models and ONNX Runtime. Neither program download includes them.
- The two programs ship independently. Their version numbers need not match. Before upgrading, check the release notes and the interfaces in each `BUILD-MANIFEST.json`. Some upgrades change the ledger format and prevent a downgrade.

</details>

<details>
<summary>Making packs, optional AI tools and offline modelling</summary>

- **Pack authors:** Use Lab to record screens and actions, define success conditions, check the pack and try a run. Recording a task, trying it and allowing it to run on a schedule are separate decisions. See the [recording guide](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-recording.md) and [operation list](https://github.com/HS7097/ActingCommand-Runtime/blob/main/contracts/lab-operations.json).
- **Optional AI tools:** The local MCP server lets an assistant check status, help build packs or investigate failures. After placing the entry program as described in the [MCP manual](https://github.com/HS7097/ActingCommand-Runtime/blob/main/apps/actinglab-mcp/MANUAL.md), `.\AC\tools\actinglab.exe --json mcp config --client codex` prints a registration snippet. It does not edit the client. What an assistant can read and what it sends to outside services depend on your permissions and client settings.
- **Offline modelling:** [acmodel](https://github.com/HS7097/ActingCommand-UI/tree/main/model) is a separate tool in the UI repository for estimating resource values and thresholds. The console does not require Python. Game-specific models and data are private.

</details>

## Files and feedback

| Where | What's there |
|---|---|
| [This repository](https://github.com/HS7097/ActingCommand) | Project guide, licensing and combined releases. Check the versions on archived materials in `bundles/` and `docs/` and on older commands in `skills/`. |
| [Runtime](https://github.com/HS7097/ActingCommand-Runtime) · [Downloads](https://github.com/HS7097/ActingCommand-Runtime/releases) | Background program, device support, scheduler, recording and diagnostics. |
| [UI](https://github.com/HS7097/ActingCommand-UI) · [Downloads](https://github.com/HS7097/ActingCommand-UI/releases) | Windows console and offline setup wizard. |
| Game packs and models | Maintained separately and not publicly available. Reinstalling the programs won't add them. |

**“This is where I got stuck” is useful feedback.** [Open an issue](https://github.com/HS7097/ActingCommand/issues) with the versions, what you tried, what you expected and what happened. Hide account details, device IDs and private paths in screenshots. Keep full configurations and ledgers off public issues.

## Licensing and credits

This repository and Runtime use [AGPL-3.0-only](LICENSE). The UI uses [GPL-3.0-only](https://github.com/HS7097/ActingCommand-UI/blob/main/LICENSE). The Arknights pack includes interface templates from MaaAssistantArknights (AGPL-3.0-only). Game names and assets belong to their respective rights holders. See the [license policy](LICENSE_POLICY.md) and [third-party notices](NOTICE.md).
