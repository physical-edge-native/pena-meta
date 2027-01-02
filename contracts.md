# Contracts between repositories

Interfaces and versions that more than one repository depends on. A change to any row is a
cross-repository change: open a proposal here first (see README).

Last checked: 2026-12-05 (the `.dynm` row follows dyne#234 and #235: new activation codes and the output clip, version still 1; the other rows stay at `v0.2.0` while erg is pinned there).

## Interfaces owned by dyne

| Contract | Where it is defined | Current version | Used by |
|---|---|---|---|
| Wire format for values exchanged between devices | `dyne/crates/dyne-wire` (`VERSION`) | **2** (24-byte header; no sequence number or CRC inside the format) | dyne, erg |
| Envelope around the wire format on real radios | `dyne/crates/dyne-wire/src/envelope.rs` (`ENV_VERSION`) | **1** | dyne |
| Solver interface (WebAssembly solver ABI: configuration keys, modes, faces, boundary kinds) | `dyne/crates/dyne-wire/src/abi.rs` | as of dyne `v0.2.0` (`2919654`) | dyne, erg |
| Model file for learned solvers (`.dynm`) | `dyne/crates/mlp-core` (magic `DYNM`) | **1**, as of dyne `1e65917` (2026-12-03): activation codes 0–5 (4 = ELU with α = 1, 5 = LeakyReLU with α = 0.01, added under `decisions/2026-12-01-new-activations-in-dynm.md`) and an optional output clip (flag bit 1, a 16-byte record). Files without the new codes or the flag are unchanged and read as before; readers older than `b969b46` refuse files that use them | dyne, erg |
| Learned-solver WebAssembly component | `dyne/crates/mlp-actor` | as of dyne `v0.2.0` (`2919654`) | dyne, erg |
| Deterministic virtual network (loss, delay, partitions; seeded) | `dyne/crates/dyne-core` | as of dyne `v0.2.0` (`2919654`) | dyne, erg |
| Rules for a device leaving and rejoining | dyne docs (`docs-site/concepts.md`) | two modes, chosen per run ([decision](decisions/2026-11-28-leaving-and-rejoining.md)): *wait and restore* (bit-exact with a fault-free run) and *continue and rejoin as new* (equals a simulator run with the same leave and join). Rejoin into the computation is **not yet** implemented on hardware (dyne #131) | dyne, erg |
| Environment export (room geometry for robot simulators: USD, MJCF) | dyne export tools | frame: Z up, units: metres, as of the dyne commit erg pins ([decision](decisions/2026-11-28-environment-export-contract.md)) | dyne, erg, phot |
| MQTT topics and messages between devices and the PC | dyne docs: `docs/2026-09-14-mqtt-control-plane.md` (control plane, JSON: `dyne/cfg/<id>`, `dyne/cfg/<id>/ack`, `dyne/ctl/all`, `dyne/ctl/<id>`, `dyne/node/<id>/status`, `field`, `sensor`, `rssi`, `rt`, `dyne/iface/<id>/residual`); `scripts/dyne_shape_msg.py` with `docs/2026-11-13-pc-pipeline-rl.md` (shape tile `dyne/node/<id>/shape`, binary `DSF1`); `docs/2026-11-13-firmware-nodes.md` (IMU samples `dyne/node/<id>/imu`, `sense` status, JSON) | as of dyne `66bc71f`: control-plane configuration `"ver": 1`, shape tile version byte 1, IMU messages unversioned ([proposal](https://github.com/physical-edge-native/pena-meta/issues/54)). The bridge adapts to these messages; Dyne does not change for it | dyne, dyne-ros |
| Split plan (`plan.json`, written by `dyne partition`) | `dyne/crates/dyne-split/src/plan.rs` (`PLAN_VERSION`) | **1**, as of dyne `bd61ae5`. A reader checks the version, ignores fields it does not know, and never writes the file. New fields may be added without a new version; a field that is removed or changes its meaning needs one. Other files of the output directory are internal to dyne | dyne, dyne-ros |

Dyne is not published on crates.io. Other repositories depend on it at a **fixed commit**.

## Pinned commits

| Repository | Depends on | Pinned commit | How | Updated |
|---|---|---|---|---|
| erg | dyne | `v0.2.0` (`2919654`) | git submodule `third_party/dyne` | 2026-11-28 (erg#91) |
| gauss | erg (robot model `models/quadruped.xml`) | `a8655b5` (merge of erg#178, body L1 with battery holders; total mass 1.326 kg) | fetched by script, checked by SHA-256 ([decision](decisions/2026-11-28-gauss-uses-ergs-model.md)) | 2026-12-13 (gauss#74; the effect study gauss#66 used `7c2f070`) |
| dyne-ros | dyne (MQTT topics and messages; test messages generated with Dyne's scripts) | `2de05d4` (2026-12-25; once meant as v0.3.0, not released) | recorded in dyne-ros (`DYNE_COMMIT`); moving it is its own dyne-ros issue and pull request | 2026-12-27 (dyne-ros#31, dyne-ros#32) |
| stokes | dyne (`heat2d-actor`, `wave2d-actor`, read by `tools/dyne-dump-heat` and `tools/dyne-dump-wave` for check V9) | `7c90731` (after dyne#320, source terms) | Cargo git dependency, recorded in `tools/DYNE_REV`; V9 checks stokes's stencils against these bit for bit | 2026-12-14 (stokes#23, stokes#24) |
| phot | dyne (the tutorial room's MJCF export, reproduced by `scripts/dyne_room.sh` and checked against Dyne's pinned CRC-32) | `3e4dfb0` (after dyne#426, snapshots from the split field when a device leaves or fails) | git submodule `third_party/dyne`; moving it is its own phot issue and pull request | 2026-12-16 (phot#76, phot#77) |
| biot | dyne (`dyne-core`, `dyne-wire`, `dyne-split` without threads or `mlp-core`) | `700a3c6` | Cargo git dependencies, recorded in `DYNE_REV`; moving it is its own biot pull request | 2027-01-02 (biot#6; exported from `60671f2`, dyne#331) |
| poise | — | — | — | — |

Rule: moving a pin is its own issue and pull request, and every bit-exact check in the dependent
repository must pass before merging.

## Shared conventions

| Convention | Value |
|---|---|
| License | MIT OR Apache-2.0, files `LICENSE-MIT` and `LICENSE-APACHE`, in every repository including the website and `.github` (code and text; [decision](decisions/2026-11-25-license-for-website-and-profile.md)) |
| Copyright line in `LICENSE-MIT` | `Copyright (c) 2026 The Physical-Edge Native contributors` |
| `CITATION.cff` license field | `Apache-2.0` with a comment that the work is dual-licensed (a list or `MIT OR Apache-2.0` breaks the Zenodo import) |
| Repository names | units of the CGS system (dyne, barye, erg, poise, gauss) for projects; descriptive names for infrastructure |
| User-facing documentation | English, canonical. The website also in Japanese (all pages, `/ja/`); Dyne's getting started, concepts and Status and limits also in Japanese; each Japanese page names the English version it is based on ([decision](decisions/2026-11-29-japanese-pages.md)). Internal working notes may be Japanese |
| Development flow | Issue → branch `<issue>-<short-english>` → pull request with `Closes #N` → CI green on Linux, macOS, Windows → merge |
| Change log | fragments in `changelog.d/`; `CHANGELOG.md` is generated |
| AI assistance | commits with agent-written code keep `Co-Authored-By:`; design records state that an AI assistant helped |
| Claims | no repository claims superiority over centralised or GPU-based approaches; measured differences are the result |
| Data hygiene | no secrets, personal data, or real MAC addresses of other people's devices in any public repository |
| Primary bit-exact check | split solution equals single-domain solution, bit for bit, also across operating systems |
| Outside contributions | through forks and pull requests; accepted under the repository's license (inbound = outbound), no sign-off or CLA ([decision](decisions/2026-11-26-outside-contributors.md)) |
| Where people go | questions: GitHub Discussions; conversation: Discord; bugs: Issues (listed in `SUPPORT.md`) |
| Review | `CODEOWNERS` names the maintainer for every file |
| Organization settings | members read-only and cannot create repositories; fork workflows need approval; GitHub recommended security configuration on all repositories; ruleset `protect-main-all` on every default branch |
