# LICENSE_POLICY.md

State as of 2026-11-13. This file records facts and the project's own rules; it is not legal advice.

## Licences of the project's own work

| Repository | Visibility | Licence of the project's own files |
| --- | --- | --- |
| HS7097/ActingCommand (this repository) | public | `AGPL-3.0-only` |
| HS7097/ActingCommand-Runtime | public | `AGPL-3.0-only` |
| HS7097/ActingCommand-UI | public | `GPL-3.0-only` (since 2026-09-17; its UI toolkit, Slint, is used under its GPLv3 option) |
| Per-game resource repositories, the Models repository, the Workflow repository | private | not published; game material in them stays the property of its rights holders |

Use the matching SPDX identifier in newly written files of each repository, for example:

```text
SPDX-License-Identifier: AGPL-3.0-only
```

This does not relicense anything that came from elsewhere. Upstream copyright notices and licence obligations are preserved where upstream material is present (see below).

## Third-party material: what is in the project today

Checked on 2026-11-12 against the `main` of each repository. Two questions are kept apart: **source code**, and **assets and data** (images, recognition templates, task data, tables).

### Upstream license matrix

Only upstream projects whose material is in use are listed.

The ACIB rows were checked separately on 2027-01-01 against the [Runtime v0.12.203 prerelease](https://github.com/HS7097/ActingCommand-Runtime/releases/tag/v0.12.203) and [Runtime #2510](https://github.com/HS7097/ActingCommand-Runtime/pull/2510). The iOS bridge (`apps/acib`) is the project's own implementation. It uses the crates below as unmodified dependencies. The Tools archive ships `acib-third-party-notices.md` beside `acib.exe`.

| Upstream project | Its licence today | Source code in our repositories | Assets and data in our repositories |
| --- | --- | --- | --- |
| [jkcoxson/idevice 0.1.68](https://github.com/jkcoxson/idevice/tree/v0.1.68) | MIT | **In v0.12.202 and v0.12.203.** ACIB uses this crate for device communication. Its notice preserves the [`core_device` module's credit](https://github.com/jkcoxson/idevice/blob/v0.1.68/idevice/src/services/core_device/mod.rs#L1-L2) to Jackson Coxson and the line `Ported from pymobiledevice3` ([that project](https://github.com/doronz88/pymobiledevice3) declares GPL-3.0). | None. |
| [rust_h265 0.5.0](https://crates.io/crates/rust_h265/0.5.0) ([source](https://github.com/roticv/rust_h265/tree/81ac0ad248ce9e7edd74a7410db0daa147d68d25)) | `MIT OR Apache-2.0`; ActingCommand selects MIT. | **Merged into Runtime `main`, not yet released.** Neither v0.12.202 nor v0.12.203 contains this HEVC decoder. The build compiles it from source into `acib.exe` alone for optional in-memory verification of short USB stream samples. [NOTICE.md](https://github.com/HS7097/ActingCommand-Runtime/blob/322c5cdc4ec0b0a6715ca68a35a25aa12c2a485d/NOTICE.md#L140) and the [ACIB notice header](https://github.com/HS7097/ActingCommand-Runtime/blob/322c5cdc4ec0b0a6715ca68a35a25aa12c2a485d/distribution/windows/acib-third-party-notices.md#L14) include `Copyright (c) 2025 roticv` and the full MIT licence. | None. |
| [MaaAssistantArknights/MaaAssistantArknights](https://github.com/MaaAssistantArknights/MaaAssistantArknights) | AGPL-3.0-only, with the project's own user agreement | None in the public repositories or in any pack: the Runtime has its own implementation that reads MAA's published task format as data. The private mirror of MAA's `resource/` tree (next column) includes one script of MAA's, `resource/tasks/MiniGame/PV-Reproduction.py`, kept as imported. | **In use.** The Arknights standard pack contains interface template images from MAA's `resource/template` (the home-screen themes, the return button, quick switch, the store and the confirmation prompts) unchanged: 711 of the 2284 image files of its 125 task packs today. The Arknights packs published in this repository's releases v0.10.3 to v0.11.4 contain such files too (386 of 1014 image files in v0.11.4). The private Arknights resource repository also keeps a mirror of MAA's `resource/` tree for reference. |

How this was checked: the public repositories were searched for licence headers, copyright lines and statements of origin, and every file of the packs, today's and the published ones, was compared by content hash with the upstream files the resource repositories recorded at import. The comparison finds unchanged files only.

### Source code adapted from other projects

| Where | From | Licence | Record |
| --- | --- | --- | --- |
| ActingCommand-Runtime, `crates/agent-forward` (ten files) | HS7097/codex-goal-lifecycle, the owner's own project | MIT | the Runtime's `NOTICE.md`; the licence text ships in the crate and each file says so at its top |

No other source file in the public repositories is copied or adapted from another project. Libraries are used as unmodified dependencies under their own licences (the Rust crates of each `Cargo.lock`).

### Third-party components that releases carry

The Runtime's own `NOTICE.md` is the authoritative list, with versions, sources, checksums and the notices that ship. In summary: Android SDK Platform-Tools (adb) in the Tools archive; the scrcpy server and OpenH264 inside the Runtime executable; the MaaTouch binary in the Runtime repository. ONNX Runtime, DirectML and the recognition models are not shipped; an operator obtains them.

### Game material

Game names, art, screenshots and anything derived from them (templates, cropped patches, coordinates, colours) remain the property of the games' rights holders. The project claims no copyright in them, and they are not covered by the licences above.

### Data taken from wikis

Part of the data in the packs and in the modelling comes from wikis. It states facts of the games, which can also be read in the games themselves, so the project treats it as the game publishers' data (see "Game material" above). When you use it, follow the terms of the wiki it came from; some of them carry non-commercial terms.

### Data taken from public game-data repositories

Part of the modelling data comes from public repositories that publish data exported from the games. Today that is [AzurLaneTools/AzurLaneData](https://github.com/AzurLaneTools/AzurLaneData), which states no licence and no terms for redistribution or attribution. Such data states facts of the games, which can also be read in the games themselves, so the project treats it as the game publishers' data (see "Game material" above). The copies of those files are kept in the project's private repositories only and are not redistributed. When you use such data, follow the terms of the repository it came from.

## Rules

- Before any upstream code or asset is copied or adapted, verify its licence from the upstream repository's own `LICENSE`, `COPYING`, `NOTICE` or equivalent files, at repository level and at file level.
- Record every copied or adapted file in the `NOTICE.md` of the repository that receives it: the upstream project and URL, the upstream path and commit, the licence and copyright notice, the local path and a summary of the changes. Keep the upstream licence text beside it.
- Whatever is distributed carries its notices: a release or a pack that contains third-party material ships the attribution and the licence text with it.
- Provide the corresponding source when distributing builds, as the licences above require.
- Prefer an own implementation from public specifications when licence compatibility is unclear, and say in the code what was used as a reference.
- Treat assets and data separately from source code. Do not assume that game screenshots, templates, icons, recognition models or data tables are covered by the same licence as code.
- `GPL-3.0-only`, `GPL-3.0-or-later`, `AGPL-3.0-only` and `AGPL-3.0-or-later` are not interchangeable; review compatibility before combining code under different ones.
- MIT-licensed code may be incorporated, with its copyright and licence notice preserved.

## Network use

`actingd` listens on the loopback address only and offers no network service. If a later component offers one, users who interact with it over a network must be able to obtain the corresponding source, as AGPL-3.0 section 13 requires.
