# PENA tools as extensions of ROS 2, preCICE and Isaac Sim

- Date: 2026-12-01
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: dyne, a new ROS 2 repository
- Issue: physical-edge-native/pena-meta#41

## Context

No PENA repository uses ROS 2. Dyne reaches Isaac Sim (USD), OpenFOAM (a case written by `dyne-foam`) and MuJoCo
(MJCF) only through exported files; none of these tools can use Dyne while it runs, and none ships a PENA package.
The maintainer wants PENA to sit on top of widely used open-source software.

## Decisions

1. **ROS 2 bridge: a separate repository.** A PC-side ROS 2 package that turns Dyne's MQTT streams into ROS 2 topics
   (the twin's shape and fields, device status) and offers configuration as services. Work may start now, including
   in the scheduled night runs. **Finishing it by 2027-02-21 is not required.**
2. **Coupling through preCICE** (an open-source library that couples separate solvers; it has an OpenFOAM adapter):
   implementation starts now, including in the night runs, in dyne. **Finishing it by 2027-02-21 is not required.**
3. **Isaac Sim extension** (stream the twin into the stage live; an Isaac Lab environment for split control):
   **recorded as an idea only.** It needs an NVIDIA GPU, which this project's CI does not have.
4. **micro-ROS on the devices is not pursued**: it needs an agent on a PC, which conflicts with running without a
   central computer.

## Constraints

- Neither extension may delay the 2027-02-21 goals of dyne (dyne#205) or erg (erg#109); in a night run they come after
  the goals' issues.
- Neither changes a contract in `contracts.md`; if one would, it is proposed here first.
- Both have a check that runs without hardware and without a GPU.

## What follows

- The maintainer creates the ROS 2 repository (recommended name `dyne-ros`; ROS 2 package `dyne_ros`).
- dyne opens an issue for the preCICE adapter: a research note (how preCICE couples solvers, which bindings Dyne can
  use, what a Dyne participant exchanges), then the adapter with a test on Linux.
