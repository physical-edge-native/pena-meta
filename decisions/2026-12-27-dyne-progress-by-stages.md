# Dyne's goals G1 to G7 are retired; progress is measured by the stages of the split-library rework

- Date: 2026-12-27
- Decided by: the maintainer (written instruction to the coordinating agent; recorded by the coordinating agent, an AI assistant)
- Affects: dyne (and, through its goals issue, the weekly check in pena-meta)
- Replaces: section 2 ("dyne's results and acceptance conditions for 2027-02-21", G1 to G6) of
  `2026-12-18-dyne-structure-and-placement-goals.md`, and the goal G7 added to it on 2026-12-19

## 1. What was decided

Dyne's goals G1 to G7 are no longer used. Dyne's progress is measured by

- **the stages of the maintainer's instructions for the rework of Dyne's split library** (dyne issue 561:
  splitting by matching the model's structure against a map of the devices), and
- **how many of the acceptance cases written for those instructions pass** (173 cases on 2026-12-27).

The instructions and the acceptance cases are private (in dyne's private repository). Public documents name the
stages by their content and give counts per stage; they do not quote case numbers, case wording, expected values or
the names of the cases' device maps.

## 2. The stages, by content

| Stage | Content |
|---|---|
| 0 | Foundation: the device map and the resource description derived from it, the coupling graph, the partition plan, determinism, the form of errors, one command |
| 1 | Matching the model's structure against the device map, and the criteria of a split: mandatory rules, the objective, exchange settings, reasons for decisions, stability checks before a run, exact training |
| 2 | The whole device map: non-uniform networks, capacity, locality, kinds of devices, sensors, cloud, power, realtime mode, and records of traffic that include raw sensor data and what one central device would need |
| 3 | Components that act on the whole field, and local time steps |
| 4 | Self-healing and operation: fallback plans, switching, restoring state, changes to the device map during a run, record and replay |
| 5 | More operators, each for inference and for training; large public models; external formats |
| 6 | Conversion to small models that talk only to their neighbours plus one global model, and mixing classical solvers with learned parts |

## 3. What happens to the work under the old goals

- Documents that steer current work by G1 to G7 (dyne's status document, its goals issue, plans and priority
  lists) are rewritten to refer to the stages. Dated records keep their text and file names and get one line
  saying that the goal labels were retired and where the work belongs now.
- Work under the old goals that no stage covers is not dropped. It is listed for the maintainer (privately, with
  the open questions of the rework): the run on real microcontroller boards, the comparison table of ways to
  split, the energy measurements on a microcontroller, the comparison of model architectures in stokes, the
  written stability result for mixed classical and learned parts, the rewrite of the README and the release, and
  the side-by-side evaluation of "all central, all local, shared".
- The decisions of `2026-12-18-dyne-structure-and-placement-goals.md` other than the goals themselves (what the
  split is centred on, erg's February plan, the division of work between stokes and dyne) are unchanged.

## 4. Not changed by this record

- Claims: nothing here says that this architecture is better than centralised or GPU-based systems.
- The name and definition of the model architecture that stage 6 produces are public wording; the maintainer
  confirms them before they enter the glossary or any public page.
