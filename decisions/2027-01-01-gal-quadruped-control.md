# gal measures the control of four-legged robots

- Date: 2027-01-01
- Decided by: the maintainer. This record was written by the coordinating agent (an AI assistant, Claude Code).
- Affects: gal, erg
- Changes: the candidate tasks of [2026-12-01-gal-architecture-evaluation.md](2026-12-01-gal-architecture-evaluation.md)
  (walking, manipulation and whole-body control at several sizes)

## Decision

1. gal is to produce findings about the control of robots. A toy task (a chain of masses) is only a test of its harness.
2. gal mainly assumes **four-legged robots**, and measures how well their control works: following commands, falls, recovery
   from a push, ground, energy. The second body after erg is another quadruped, not an arm.
3. The first comparison is **erg walking in simulation**: a Structure-Native Model (one small model per leg and one global
   model) against a central policy, under the same delays, losses and failures (gal#57).

Results in which the Structure-Native Model does worse are reported with the same weight. Nothing is rented.
