# Repositories

The source for the repository table on the project website and the organization profile.
Update this file first; the coordinating agent checks that the website and the profile match it.

Last checked: 2026-11-25 (report `reports/2026-11-25.md`).

| Repository | The question it answers | Status | Depends on | Maintainer |
|---|---|---|---|---|
| [dyne](https://github.com/physical-edge-native/dyne) | Can a physical model be split across many small devices, kept bit-exact with a single computer through loss, delay, joining and leaving, and fed by local sensors? | research prototype, v0.2.0 (DOI 10.5281/zenodo.24241009) | — | gunjou-like |
| [erg](https://github.com/physical-edge-native/erg) | On the same small four-legged robot, built from hobby servos and microcontrollers and without vision, how does control split over the legs (neighbour-only exchange) differ from one central policy? | early: design records (scope, robot and comparison, expected differences, parts list, frame of the first leg, walking targets), MuJoCo model following a printed frame with a 10 s standing test, per-leg environment with walking commands, frame script and parts list for one leg, Dyne submodule with a bit-exact check, CI; no training or hardware yet | dyne | gunjou-like |
| [gauss](https://github.com/physical-edge-native/gauss) | The same comparison as a question of control architecture, in simulation across sizes and kinds of robots (small and industrial quadrupeds, an arm, a humanoid) ([decision](decisions/2026-11-27-robot-repository-roles.md)) | early: first effect study in simulation running (per-leg split against one central policy on a simulated small quadruped, same body, sensors and training budget; split-policy width search under way, misses recorded as results); no hardware | erg (the MuJoCo model, at a recorded erg commit) | gunjou-like |
| [poise](https://github.com/physical-edge-native/poise) | Can a soft robot body be used as part of the computation (physical reservoir computing) for control? | just started: README only; research and design only until February 2027 | — | gunjou-like |
| [physical-edge-native.github.io](https://github.com/physical-edge-native/physical-edge-native.github.io) | The project website | live | — | gunjou-like |
| [.github](https://github.com/physical-edge-native/.github) | Organization profile, shared issue templates, code of conduct | live | — | gunjou-like |
| [gal](https://github.com/physical-edge-native/gal) | On a given robot-control task, what does each model architecture gain and lose, by measurement and by theory? ([decision](decisions/2026-12-01-gal-architecture-evaluation.md), [scope narrowed](decisions/2026-12-02-evaluation-repositories-and-erg-comparison.md)) | just started (created 2026-12-01): research note and design until February 2027 | — | gunjou-like |
| [dyne-ros](https://github.com/physical-edge-native/dyne-ros) | Dyne's twin and devices seen and configured from ROS 2 ([decision](decisions/2026-12-01-ecosystem-extensions.md)) | just started (created 2026-12-01); not required by 2027-02-21 | dyne | gunjou-like |
| [stokes](https://github.com/physical-edge-native/stokes) | For predicting a physical field from sensors spread in a space, what does each model architecture (one global model, a swarm of local models with or without a small global model, local classical solvers) gain and lose? ([decision](decisions/2026-12-02-evaluation-repositories-and-erg-comparison.md)) | just started (created 2026-12-02): research and design until February 2027 | — | gunjou-like |
| [phot](https://github.com/physical-edge-native/phot) | For telling the state of a space (geometry, objects, people, a robot's position) from sensors, what does each architecture of an observation model gain and lose, and what changes when it computes on the robot, on devices in the space, or on both? ([decision](decisions/2026-12-02-evaluation-repositories-and-erg-comparison.md), [purpose clarified](decisions/2027-01-01-phot-purpose.md)) | early: first comparison, of where the computation is done, finished in simulation (robot only, space devices only, both; non-visual sensors in Dyne's tutorial room). Results are recorded as measured under the shared comparison rules, including where the device-based set-ups are worse; not tuned, simulated network only, no hardware. Architectures are not compared yet | dyne | gunjou-like |
| [biot](https://github.com/physical-edge-native/biot) | The digital twin moved out of dyne: the room shape and the physical fields on it, built from sensors placed in a space, and exported to robot and fluid simulators (USD, MJCF, OpenFOAM) ([decision](decisions/2026-12-11-dyne-as-partitioning-library.md), [move](decisions/2026-12-13-dyne-twin-move-and-library-first.md)) | just started (created 2026-12-17): imported from dyne at `60671f2` with its history (biot#1); CI green on Linux, macOS and Windows with the same bit-exact results as dyne; dyne removes the moved files next (dyne#331) | dyne | gunjou-like |
| [barye](https://github.com/physical-edge-native/barye) | (merged into dyne on 2026-11-16) | archived | — | — |
| pena-meta | Cross-repository contracts and decisions | this repository | — | gunjou-like |

## Starting a new repository

A new repository is created only after a proposal here states:
1. the question only that repository answers, and its relation to PENA;
2. why it is not part of an existing repository;
3. who maintains it.

New repositories start with `LICENSE-MIT`, `LICENSE-APACHE`, a README with a status line, and a row in
this table.
