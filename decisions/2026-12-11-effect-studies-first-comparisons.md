# Effect studies: gauss joins, gal defines the measures first, one first comparison per model

- Date: 2026-12-11
- Decided by: the maintainer (level 2). Relayed by the maintainer to the coordinating agent; this record was written
  by the coordinating agent (an AI assistant, Claude Code).
- Affects: gauss, gal, stokes, phot, dyne, erg
- Amends: `2026-12-11-dyne-as-partitioning-library.md`. Its line "gauss, gal, erg (c): roles unchanged" under
  "Effect studies" is replaced by decision 1 below, and its goal order for dyne is made precise by decision 3.
  The rest of that record stands.

## Decisions

1. **gauss, gal and erg.**
   - **gauss starts an effect study in simulation now** (the control part). It compares split control (one
     controller per leg, exchanging values with its neighbours only) with one policy that sees the whole body, with
     the same body, the same sensors and the same training budget. No hardware and no GPU. Hypotheses and pass
     conditions are written in a design record before measuring.
   - **gal stays research and design until February 2027**, but it publishes first, by about the end of December,
     the definitions that the effect studies use: the measures, the pass conditions and the conditions of a fair
     comparison (same budget, same sensors). stokes, phot and gauss follow those definitions.
   - **erg keeps its role** and its hardware plan for February (`2026-12-09-erg-parts-in-february.md`).
2. **One first comparison per model, so that the effect studies are ready by the end of January 2027.**
   - **Prediction (stokes):** dyne's existing heat and wave solvers; one large model, a swarm of small models, and
     classical solvers in place.
   - **Perception (phot):** the furnished room of dyne's tutorial, with a few devices in the space that carry
     sensors other than cameras (distance sensors, thermometers, IMUs), and one robot moving along a fixed path. The
     robot's control is not part of the comparison. What is estimated is the state around the robot that it needs to
     move: obstacle positions, the room's shape and nearby physical fields. Three set-ups are compared: the robot
     alone (computing on a GPU inside the robot, or sending to the cloud), the devices in the space alone, and the
     robot and the devices sharing the work in one network. Measures: accuracy of the estimate, data sent, computation
     on each device, delay of one step, and the blind spots that remain.
   - **Control (gauss):** erg's MuJoCo quadruped model, per-leg split against a whole-body policy. The erg version
     used is recorded as the commit erg has pinned.
3. **dyne measures energy on the ESP32 first.** The energy to send one bit and the energy of one computation on the
   device are measured before the digital twin is moved out, so that the simulators' counts (data sent,
   computations) can be turned into energy. If the equipment lists have no instrument for current, the maintainer is
   asked. Assumed prices of sensors and computers are proposed with sources and used only after the maintainer has
   agreed to them. dyne's order of work: the effect study (including the ESP32 energy measurement), then moving the
   digital twin out, then the library documents.
4. **The combined set-up (use e: the twin and the robot in one network) is joined only after prediction,
   perception and control have results.** At 2027-02-21 it is acceptable to have numbers for prediction, perception
   and control, and for e only estimates and a plan.
5. **What simulation cannot measure is out of scope until 2027-02-21 and recorded as a limit:** delay on real
   hardware, real energy of devices other than the ESP32, and ease of use.

## Reasons

The maintainer's.

## What follows

- Issue proposals for gauss, gal, stokes, phot and dyne, and the update proposals for dyne#205 and erg#109, follow
  this record. They are filed after the maintainer confirms them.
- gal's definitions come first; the other design records refer to them.
