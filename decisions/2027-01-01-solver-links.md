# Optional exports of a solver: up to nine links, and new input at every use

- Date: 2027-01-01
- Decided by: the coordinating agent (an AI assistant, Claude Code), under
  [2026-12-13-coordinator-decides-except-spending.md](2026-12-13-coordinator-decides-except-spending.md). The maintainer can
  overturn it.
- Affects: dyne (solver interface); erg, phot, biot and dyne-ros only when they move the commit of dyne they pin
- Proposals: physical-edge-native/dyne#594 (links), physical-edge-native/dyne#608 (input)

## Background

A solver on a microcontroller has four links. One goes to the global model, so a part has at most three neighbours, and an
inner part of a room divided in two directions is refused.

## Decision

1. A solver that takes more than four links exports `dyne_max_links() -> u32`. The firmware accepts at most **nine**: eight
   neighbours and the global model. A solver without the export has four, as before.
2. Faces 0 to 3 keep their numbers and meaning. Faces 4 and up have no direction.
3. Solvers written before are loaded and called exactly as before, and their results stay bit-identical. Old firmware refuses
   a file with more than four links; it must not compute it wrongly.
4. The message format does not change.

## Second decision: new input at every use

Small models on boards read their input from a file; a run with live sensors needs the newest values at every use.

1. A solver that takes them exports `dyne_input_len() -> u32`, the number of values of one use, and
   `dyne_input(k: u32, value: f64) -> i32`, called with all values in order from 0 before the first message of the use is read.
   Result 0: taken; 1: refused, nothing changed.
2. A solver without the two exports is loaded and called as before. The message format does not change.
3. Values are what a device computed from its own sensors, not raw readings: raw data does not leave the device that measured it.

Checked on simulated boards through the firmware's own C code (physical-edge-native/dyne#617), not yet on a real board.

## Why nine links, not five or eight

Five links fit today's fixed arrays but not diagonal neighbours in two dimensions. With one pool of memory shared by all links,
nine cost about 0.3 KB in `split-actor` and `sn-actor` and 2 to 4 KB in the airflow solver (from the builds in
physical-edge-native/dyne#602), so a second change of the interface is avoided.

## Conditions before it is merged in dyne

- All earlier runs on simulated boards are bit-identical, and every solver still fits its build.
- The firmware's memory per link in use is stated. Computed: about 5.9 KB, 54 KB for nine, which needs external RAM; a board
  without it has room for about six at most (an estimate, not tried).
- `contracts.md` names the dyne commit that contains the change, once it is on dyne's main.
