# Definition of a Structure-Native Model

- Date: 2027-01-01 (the definition was decided on 2026-12-27; that every composition has a global model was confirmed on 2027-01-01)
- Decided by: the maintainer. This record was written by the coordinating agent (an AI assistant, Claude Code).
- Affects: dyne, erg, gal, stokes, phot, the demo repository, `glossary.md`

## Two names for two levels

- **PENA (Physical-Edge Native Architecture)** names the system: where the computing is done. It is compared with
  cloud-native, centralised systems.
- **Structure-Native Model** names the architecture of a Physical AI model that follows PENA. It is compared with
  central model architectures such as the transformer, in which every element attends to every other.

## Decision

A model is called a Structure-Native Model only when **all four conditions** hold:

1. **Mapping to devices.** Each small model and the global model sits on exactly one real device. Data that passes between
   models on different devices is real traffic on the network between them.
2. **Division by structure.** How the model is divided follows from the structure of what is computed (the equations, a
   robot's body) matched with the devices: their speed, memory, place and network.
3. **Neighbours only.** Small models exchange with neighbouring small models only. Between a small model and the global
   model only summaries and corrections pass. Who is a neighbour is not fixed: it is worked out again when a device
   fails, moves, joins or leaves, or when a link changes.
4. **One global model.** There is exactly one, in every composition. It receives summaries from the small models and sends
   corrections back.

Optional: shared weights, and classical solvers in place of some or all models. Three compositions follow: all neural
networks; some small models replaced by physics solvers; all physics solvers. The last one also needs its global model.
What sets it apart from classical domain decomposition is the mapping to real devices, neighbours that change, and the
global model.

Losing the global model's device for a time does not change what the model is; the run reports degraded operation.

## What follows

- dyne's plan records `kind` (`structure_native`, `exact_partition` or `distributed`) and whether each condition holds.
  A result whose `kind` is not `structure_native` is never reported as one of a Structure-Native Model.
- Small models without a global model (for example a per-leg policy whose legs only talk to their neighbours) are
  `distributed`. Earlier results of that form in erg, gauss, stokes and phot keep their names and are not relabelled.
- No claim that Structure-Native Models are better than central ones. Comparisons report losses with the same weight.
