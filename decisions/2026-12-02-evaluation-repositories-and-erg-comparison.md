# Evaluation repositories split by kind of model, and erg's comparison target

- Date: 2026-12-02
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: gal (scope narrowed), two new repositories `stokes` (field-prediction models) and `phot` (perception models), erg, gauss, dyne
- Issue: physical-edge-native/pena-meta#45
- Supersedes: item 1 of `2026-12-01-gal-architecture-evaluation.md` as far as gal's scope is concerned

## Context

On 2026-12-01 gal was created to evaluate model architectures for physical AI, "robot control and physical sensing".
Gathering evidence for PENA's possible advantages (2026-12-02) showed three things:

- For a quadruped's walking policy, neither a central policy nor per-leg policies are large enough to need a GPU
  (a central policy of erg's size is a few thousand multiply-adds per step). If PENA reduces GPU consumption, the more
  promising places are **predicting physical fields** (a swarm of local models with a small global model, and
  classical solvers where the field changes slowly) and **perception** (devices in the space computing its state and
  handing it to a robot, so the robot carries less perception computation).
- These three kinds of model (robot control, field prediction, perception) have different tasks, metrics and
  baselines; one repository for all three would mix them.
- erg's low parts cost comes mostly from its cheap servos and small body, not from PENA's split control; and quadrupeds
  of erg's size that can be developed on already exist. A large commercial quadruped of another size is not a fair
  reference for erg's cost.

## Decisions

1. **gal is narrowed to evaluating model architectures for robot control.** "Physical sensing" is removed from gal's
   scope and README. gauss remains gal's first user.
2. **A new repository evaluates models that predict physical fields** (heat, air, humidity, waves and vibration, as
   Dyne does): **`stokes`**, named after the CGS unit of kinematic viscosity. The comparison of a swarm of local models
   with a small global model, and of replacing local models with classical solvers where the field changes slowly, is
   built there, not in gal.
3. **A new repository evaluates perception models**: what a robot or a system needs to know about the state of a
   space (geometry, obstacles, objects, people, its own position), and how much of that computation can be done by
   devices in the space and handed over, instead of being carried by the robot: **`phot`**, named after the CGS unit of
   illuminance.
4. **erg's reference for cost and capability is a developable quadruped of the same size**, not a large commercial
   quadruped of another size and sensor set.

## Rules for the new repositories

- Until 2027-02-21: research and design only (the question, the metrics, how comparisons are made and their pass
  conditions written before any experiment). Implementation and experiments after that. The 2027-02-21 results
  presentation and erg's work come first; bringing work forward is the maintainer's decision.
- No claim that any architecture, PENA's included, is better; the measured and derived differences, including where
  PENA is worse, are the result.
- Dyne stays the implementation; the evaluation repositories evaluate architectures and may use Dyne's components.
- The split of topics between field prediction and perception, and which repository is canonical where they overlap,
  is written in both repositories' scope records (proposal in the issue of this decision).

## Options considered

- Keep everything in gal (one tool, but tasks, metrics and baselines of three different kinds mixed).
- **One repository per kind of model — chosen.**
- For erg's reference: a large developable commercial quadruped (different size, sensors and on-board computer) or
  **developable quadrupeds of erg's size — chosen**.

## What follows

- The maintainer creates `stokes` and `phot` (names chosen on 2026-12-02); `repos.md` gets their rows, and the website's
  repository table is updated through a proposal in the website repository (public wording is confirmed first).
- gal's README and its scope record are rewritten for robot control only (public wording: proposed in a gal pull
  request for the maintainer).
- erg adds a short research note comparing developable quadrupeds of its size (prices kept out of public text where
  the maintainer asks).
