# gal: a new repository to evaluate model architectures for physical AI

- Date: 2026-12-01
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: gal (new), gauss (first user), dyne, poise, erg (sources of architectures and numbers)
- Issue: physical-edge-native/pena-meta#42

## Context

gauss compares split control (one controller per part, exchanging values only with neighbours, as PENA does) with
one central policy. The maintainer expects PENA to show some advantages but does not expect it to be the best
architecture everywhere. Future model development, and the evaluation of models developed elsewhere, need a general
way to compare architectures for robot control and physical sensing on many tasks, from measured metrics and from
theory, to speed up the search for good architectures.

## Decision

1. **A new public repository, `gal`** (named, like dyne, erg, gauss and poise, after a CGS unit: the gal, a unit of
   acceleration). The question only it answers: *on a given task, what does each model architecture for physical AI
   gain and lose, by measurement and by theory?* It is not part of gauss because gauss answers one comparison (split
   against central control on robots); gal is a general tool that gauss and outside users apply.
2. **First scope: (c)** — a research note and the design of theoretical metrics first (including a survey of existing
   benchmarks, so that gal adds what is missing), then a CPU-only harness that compares two architectures on one task.
3. **gauss uses gal.** gauss keeps its robot experiments and becomes gal's first user; its comparison code is not moved.
4. **Timing:** December 2026 to January 2027 for the research note and the design only; implementation after
   2027-02-21, so that the 2/21 goals of dyne and erg keep their time.

## Constraints

- Small CPU-only versions of every benchmark run in CI; GPU runs are optional and their cost is recorded.
- No claim that any architecture, PENA's included, is best overall.
- Licence MIT OR Apache-2.0, as in the other repositories.

## Options considered

- Scope: (a) theory first; (b) a CPU harness first; **(c) both, the note leading — chosen**.
- gauss: **gauss uses gal — chosen**; gauss's comparison code moves into gal.
- Timing: **design now, implementation after 2/21 — chosen**; implementation now.

## What follows

- The maintainer creates `physical-edge-native/gal` on GitHub (the coordinator cannot create repositories).
- The first issue (research note: State of the field and theoretical metrics) and the standard files
  (`LICENSE-MIT`, `LICENSE-APACHE`, README with a status line, CLAUDE.md with the cross-repository section, labels,
  protection of main) follow.
