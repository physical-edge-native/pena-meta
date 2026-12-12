# Dyne's axis is splitting problems across the compute at hand; the twin moves to its own repository; effect studies start now

- Date: 2026-12-11
- Decided by: the maintainer (level 2). Relayed by the maintainer to the coordinating agent; this record was written
  by the coordinating agent (an AI assistant, Claude Code).
- Affects: dyne, stokes, phot, erg, gauss, gal, dyne-ros, a new repository for the digital twin, the website
- Supersedes: the rule "Until 2027-02-21: research and design only" of
  `2026-12-02-evaluation-repositories-and-erg-comparison.md`, for stokes and phot (decision 5 below). The rest of that
  record stands.
- Related: `2026-11-28-environment-export-contract.md` (its owner changes, decision 4), dyne#205 and erg#109 (goals
  for 2027-02-21)

## Decisions

1. **Dyne's axis.** Dyne is a library for splitting a large problem into small ones and solving them, in parallel or
   queued, on the compute that is at hand at that time and place (low-cost GPUs, CPUs, microcontrollers). The
   following are uses of it, side by side; none of them is the axis:
   - a. prediction models: a digital twin built by devices placed in a space (its shape, with physical fields on
     it). Kept as a first step for bringing physical AI into a site. There is no evidence that Dyne is the best tool
     if building a twin is the only aim;
   - b. perception models: what a robot observes with its sensors;
   - c. robot-control models (erg is one example);
   - d. any large physical simulation or heavy AI model that is to be split so that it runs on a smaller class of
     compute (GPU to low-cost GPU, GPU to CPU, CPU to microcontroller);
   - e. lower cost through PENA, for example parts inside a robot and devices in the space computing together.
2. **General splitting.** Dyne splits a model the user brings (prediction, perception or control) by looking at its
   structure: spatial neighbourhood for partial differential equations, joint connectivity for a body's motion, the
   computation graph for a neural network. The common form is: **split a dependency graph, taking into account each
   device's compute, memory, power, communication cost and deadline**. Following PENA's assumptions, the split has
   three aims and constraints: reduce communication; never move raw data across an owner's boundary; decide what is
   left to a central computer. These stay: split results equal the unsplit result bit for bit; correct operation
   under message loss and delay; microcontrollers are in scope. Splitting neural networks is limited to components
   of physical AI.
3. **Repositories.**

   | Use | Repository |
   |---|---|
   | The axis (the splitting library) and d | dyne |
   | a | implementation: a new repository split out of dyne (decision 4); comparison of architectures: stokes |
   | b | phot |
   | c | erg (hardware), gauss (robots of other sizes, in simulation), gal (evaluating architectures) |
   | e | phot leads |

4. **The digital-twin implementation moves out of dyne now**, into a new repository whose name the maintainer
   chooses. (Named **biot** on 2026-12-12: the CGS unit of electric current, like the other repositories' CGS names.) dyne is reworked to be easy to use as a library, from a user's point of view.
   - The firmware that runs Dyne on microcontrollers (`node-esp32`) stays in dyne.
   - The environment export (USD, MJCF) is a contract owned by dyne and used by erg. Moving its owner is proposed
     here first (see "What follows"). The frame (Z up) and the units (metres) do not change, so that erg's training is
     not interrupted.
   - Target: before the feature freeze at the end of January 2027. Where it competes with the effect studies, the
     effect studies come first.
5. **stokes and phot start effect studies in simulation now**, instead of research and design only until
   2027-02-21. No hardware and no additional equipment. Hypotheses and pass conditions are written in a design record
   before measuring. erg's hardware work in February keeps its priority.
6. **Positioning in READMEs and on the website changes only after the implementation has moved.** Public wording is
   confirmed by the maintainer first, as always.
7. **December and January: work that needs no additional equipment.**

## Effect studies (first priority)

Show in numbers what gets better and what gets worse when PENA is used. No claim that PENA is better overall than a
central architecture; strong and weak results are both recorded.

- **phot (b, e):** the same space and robot under two architectures. *Current practice*: the twin on a cloud GPU,
  the robot on its own GPU, observing and controlling separately. *PENA*: devices in the space and parts of the robot
  share observation and computation in one network. Measures: total cost of sensors and computers, data sent to a
  GPU and GPU use, radio energy, accuracy, delay of one step.
- **stokes (a):** predicting a physical field with one large model; a swarm of small models, with and without a small
  global model; classical solvers in place. Also how much GPU use falls when the parts a classical solver can handle
  are solved classically.
- **dyne (d):** accuracy and stability when classical and learned computation are mixed, and whether existing tools
  (for example NVIDIA PhysicsNeMo and preCICE) have a mechanism that guarantees stability; on the ESP32 devices on
  hand, the energy to send one bit against the number of computations that energy pays for on the device (a current
  meter is used only if the equipment lists have one; otherwise the maintainer is asked).
- **gauss, gal, erg (c):** roles unchanged. (Replaced the same day by `2026-12-11-effect-studies-first-comparisons.md`: gauss starts an effect study, gal defines the measures first, erg unchanged.)

## Goals for December and January

If time runs short, keep them from the top:

1. the effect studies above;
2. the twin moved out of dyne, and dyne made easy to use as a library (README and usage documents rewritten from a
   user's point of view);
3. a design of the common form of splitting, and a survey of existing tools (MPI, PETSc, METIS, DeepSpeed, JAX,
   federated learning, split computing, distributed inference in TinyML, ROS 2, preCICE, distributed estimation in
   sensor networks), including, with sources, where they assume a single administrator and a data centre's fast
   network;
4. a document of the conditions for bit-exact results (where it is guaranteed and where it breaks), backed by tests;
5. a prototype of splitting: heat, waves and a small neural network split by the same mechanism, run on the ESP32
   devices on hand and on a PC's CPU;
6. real-time measurements: the delay of one step, so that a split that meets a deadline can be chosen;
7. structure-aware splitting compared with general graph partitioning;
8. erg: whether its split by body structure (per leg) can be written with the mechanism of goal 5; the parts list for
   February made final;
9. execution environments compared (WAMR and WASI, ONNX runtimes and other light runtimes, and Dyne's firmware);
10. repeating the twin experiments: lower priority.

## Writing rule

New documents do not present the digital twin as Dyne's main use.

## Reasons

The maintainer's. The internal notes behind them are not public.

## What follows

- The maintainer chooses the new repository's name (**biot**, chosen 2026-12-12); it is created as `repos.md` asks
  ("Starting a new repository"): this record states its question and why it leaves dyne, and the maintainer maintains it.
- A proposal here moves the environment-export contract's owner from dyne to the new repository, frame and units
  unchanged; erg keeps its pinned dyne commit until it moves to the new repository in its own issue.
- `repos.md` rows for dyne, stokes, phot and the new repository are proposed for the maintainer, and applied when the
  positioning changes (decision 6).
- dyne#205 and erg#109 (goals for 2027-02-21) are updated after the maintainer confirms the proposals.
