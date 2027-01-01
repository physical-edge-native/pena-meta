# erg: a robot others can build, train and develop on

- Date: 2027-01-01 (decided on 2026-12-19, recorded here now)
- Decided by: the maintainer. This record was written by the coordinating agent (an AI assistant, Claude Code).
- Affects: erg, dyne-ros (a later bridge), gal (the training interface)
- Design: erg [`docs/design/2026-12-19-build-train-develop.md`](https://github.com/physical-edge-native/erg/blob/main/docs/design/2026-12-19-build-train-develop.md) (erg#190, erg#191)

## Decision

Beside the comparison of split and central control, erg aims at three things, without changing the body:

1. **Others can build the same robot**: CAD, parts list, wiring without solder and a build guide are in the repository.
2. **Users train their own policies** by reinforcement learning on CPUs, in erg's simulation. They may change the reward,
   the network and the training settings; the sensors and the servo model stay fixed, so that policies stay comparable
   and run on the robot.
3. **A software development kit (SDK)**: a versioned specification of commands and telemetry, a Python client for the PC, a
   package format for policies, an interface for a payload at the head, and a safety layer in the leg firmware that user
   code cannot bypass.

## State and order

| Part | State on 2027-01-01 |
|---|---|
| Design record; specification of commands and telemetry (version 1, a document) | on erg's main |
| Training interface compatible with Gymnasium, with a test | on erg's main |
| Build guide, Python client, policy package format, safety layer in the firmware | planned after 2027-02-21, each in its own issue |
| WebAssembly components of users on the leg boards; a ROS 2 bridge | candidates, not planned |
