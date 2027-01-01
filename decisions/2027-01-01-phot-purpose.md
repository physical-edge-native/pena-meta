# phot evaluates the architectures of observation models; where they compute is one axis of the comparison

- Date: 2027-01-01
- Decided by: the maintainer. This record was written by the coordinating agent (an AI assistant, Claude Code).
- Affects: phot, `repos.md`, the website's repository table
- Clarifies: decision 3 of `2026-12-02-evaluation-repositories-and-erg-comparison.md`

## Context

On 2026-12-02 the maintainer split the evaluation repositories by kind of model: gal for control, stokes for field
prediction, phot for perception (observation) models. The scope draft in pena-meta#45, written by an AI assistant, then
gave phot one question only: how much perception computation a robot must carry when the state of a space is computed on
the robot, by devices in the space, or by both. Nobody objected, so it was taken as the starting point and became the
purpose in phot's README and CLAUDE.md. It is narrower than the decision: it compares where a model computes, not how
the model is built. The maintainer noticed this on 2027-01-01.

## Decision

1. **phot's purpose is to show, by measurement, what each architecture of an observation model gains and loses** in
   telling the state of a space (its geometry, free space, objects, people, a robot's own position) from sensors.
2. The comparison has **two axes**:
   - **the architecture**: one large model that sees all sensors; a swarm of small models that exchange values with their
     neighbours only, with and without a small global model; classical methods;
   - **where it computes**: on the robot, on devices in the space, or on both.
3. **The results so far stay valid** as results on the second axis. The first comparison of 2026-12-11 is not changed.
4. Unchanged: the boundary with stokes (pena-meta#45), the shared definitions of gal, and that no architecture, PENA's
   included, is claimed to be better.

## What follows

- phot's CLAUDE.md and the row in `repos.md` are changed now.
- phot's README and the website's table are public wording: the maintainer confirms the text first.
- No comparison on the first axis starts until the maintainer says so. Its hypotheses, measures and pass conditions are
  written in a design record before anything is measured.
