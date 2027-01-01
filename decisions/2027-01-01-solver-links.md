# A solver may use up to nine links, by an optional export

- Date: 2027-01-01
- Decided by: the coordinating agent (an AI assistant, Claude Code), under
  [2026-12-13-coordinator-decides-except-spending.md](2026-12-13-coordinator-decides-except-spending.md). The maintainer can
  overturn it.
- Affects: dyne (solver interface); erg, phot, biot and dyne-ros only when they move the commit of dyne they pin
- Proposal: physical-edge-native/dyne#594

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

## Why not five or eight

Five links fit today's fixed arrays but not diagonal neighbours in two dimensions. With one pool of memory shared by all links,
nine cost about 0.3 KB in `split-actor` and `sn-actor` and 2 to 4 KB in the airflow solver (from the builds in
physical-edge-native/dyne#602), so a second change of the interface is avoided.

## Conditions before it is merged in dyne

- All earlier runs on simulated boards are bit-identical, and every solver still fits its build.
- The firmware's memory per link in use is stated. Computed: about 5.9 KB, 54 KB for nine, which needs external RAM; a board
  without it has room for about six at most (an estimate, not tried).
- `contracts.md` names the dyne commit that contains the change, once it is on dyne's main.
