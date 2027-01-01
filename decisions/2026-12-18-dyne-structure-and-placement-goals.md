# Dyne: the model's structure and the devices' placement at the centre; goals for 2027-02-21 (2026-12-18)

- **Decided by:** the maintainer, 2026-12-18. Relayed by the maintainer's conversational assistant and recorded by the
  coordinating agent (an AI assistant, Claude Code).
- **Builds on:** [`2026-12-11-dyne-as-partitioning-library.md`](2026-12-11-dyne-as-partitioning-library.md),
  [`2026-12-11-effect-studies-first-comparisons.md`](2026-12-11-effect-studies-first-comparisons.md),
  [`2026-12-13-dyne-twin-move-and-library-first.md`](2026-12-13-dyne-twin-move-and-library-first.md).
- **Replaces:** the goal list of dyne#205 and the dated milestones of erg#109, as far as they differ from this record.

> **2026-12-27:** the goals G1 to G7 in this record are retired. Dyne's progress is measured by the stages in
> `2026-12-27-dyne-progress-by-stages.md`. The other decisions in this record stand.

## 1. What sits at the centre of Dyne's splitting

In high-performance computing, where a computer sits has nothing to do with the problem's space. Under PENA, the problem's
space and the devices' space are the same physical space. The model's structure and the devices' placement are that one
space seen from the problem's side and from the devices' side. **Overlaying the two is the centre of Dyne's splitting.**
On dyne main of 2026-12-18 neither is used:
- devices have no position, and links have no distance;
- the simulated boards' radio is a placeholder star through one access point;
- the central flag on a device is read by no split decision.

The split decision takes in:
- **The devices' placement.** This means each device's position, which devices its radio actually reaches, and a
  communication cost that grows with distance. Positions come from the existing replaceable sources (injected from a PC,
  estimated from signal strength, or others).
- **The mapping between the problem's space and the devices' space.** A region goes, by default, on the device at that
  place. Moving it elsewhere is decided by the cost of carrying its data.
- **The physics**:
  - coupling strength, such as walls and differing conductivity;
  - time scales, meaning stability conditions and the delay each coupling allows;
  - components that spread over the whole domain.
- **Sharing with a central machine (dyne#473) takes in the coarse-problem idea of domain-decomposition methods.** The
  slow, domain-wide components (a field's mean, a body's attitude) go to the central machine, and the fine local
  motion stays on the edge devices. Whether this split can be derived from the equations is studied, and prior work is
  summarised with sources in `docs/research`.
- **An option to exchange slowly changing parts once every few steps.** It is optional, and the default stays
  bit-exact.

The issue for the physics and the devices' placement has priority equal to or above dyne#472 (reading structure
automatically). Reading structure automatically is about ease of use. This issue is the reason Dyne differs from
general partitioning.

The measures that show the value of structure are fixed before more comparisons, together with gal's definitions. They
cover not only traffic but also robustness to delay, stability, and shapes that fit microcontrollers. Dyne's record of
2026-12-18 (`docs/design/2026-12-18-structure-aware-split-measures.md`) is the start; placement and physics measures
are added to it.

## 2. dyne: what is shown on 2027-02-21, and the acceptance conditions

**To show:** a physics computation at a scale that needs a GPU is split by looking at the model's mathematical structure
and the devices' placement. It is solved on small computers at hand, with the same result (bit for bit) however it is
split. Together with this, the first figures for a research question: learned models that exchange values only with
their physical neighbours.

**G1, the main result: a room's 3D airflow, by a classical solver, without a GPU.**
1. Scale: the computation's total state is larger than 6 GB, the GPU memory of the GPU on hand (an NVIDIA GTX 1660 SUPER with 6 GB; first reported as a GTX 1060, corrected 2026-12-18).
2. It runs to the end on a PC's CPU at hand, split into regions, with parallel runs and a work queue combined. The time
   taken is recorded; speed is not a condition.
3. Bit-exactness:
   - at a scale that fits on one machine, the split solution and the single solution agree bit for bit;
   - at the large scale, solutions with different splits, region counts and queue orders agree bit for bit with each other.
4. A coarse version runs on 16 ESP32 boards in hardware and agrees bit for bit with the PC's single solution, also with
   message loss injected.
5. A comparison table of three splits:
   - a split that uses the physics (walls) and the devices' placement;
   - a general split that does not look at structure;
   - everything on one central machine.
   
   It shows traffic, one step's delay, and the messages sent and received on the hardware. Wins and losses are both
   recorded. Which is better is not a pass condition.

**G2, a research question: learned models with local exchange only.**
- The question: "On small computers spread through a space, do models that exchange values only with their physical
  neighbours fit better than a transformer that sees everything?"
- The comparison is done in stokes, as part of stokes's prediction comparison (graph neural network, transformer,
  classical solver).
- dyne's part is to split the local model and run it on CPUs, bit-exact with the single solution, with a small ESP32
  version if it fits.
- Hypotheses and pass conditions are written in a design record before measuring. Which is better is not a pass
  condition. No claim that it beats a transformer.

**G3, the effect study.**
- Measure on an ESP32 the energy to send one bit and the energy of one computation.
- Turn stokes's, phot's and gauss's comparisons into one table using gal's measures, with traffic converted to energy.

**G4, the theory of the guarantee.**
- Predict by theory the stability boundary when classical and learned solvers are mixed.
- Reproduce that boundary in the simulator.

**G5, the library.**
- ONNX models (dense networks and graph neural networks) go from the model to a split run with one command.
- The README and the usage guide are rewritten around two points: a toolchain that splits by the mathematical structure
  of models, and the foundation for a transitional period. This is public wording, so the maintainer confirms it.
- A versioned release, with CI green on three operating systems.

**G6, sharing with a central machine.**
- All central, all edge and shared can be evaluated and one chosen.
- If an automatic decision is not reached, that is recorded as a limit.

**G7, a small split training (added 2026-12-19 by the maintainer's decision on dyne#498).**
- One small region-local model, shared by every region, is trained split over 1, 2, 4 and 8 CPUs, with the per-region
  gradients summed in a fixed global order.
- Pass condition: after N updates its parameters are bit-identical to one-machine training with the same data order
  and grouping, pinned in CI on three operating systems.
- Traffic and memory per device are reported, and the model's error against the classical solver is reported but is
  not a condition.
- Background: `2026-12-18-training-and-foundation-models.md`.
- Cost: about 5–7 days of agent work. The automatic part of G5 (one command from ONNX) is delayed to make room.

**What to cut first if time runs short, in order** (amended 2026-12-19 for G7):
1. G6;
2. the automatic part of G5;
3. G7;
4. the ESP32 version of G2;
5. G1 item 4's board count, from 16 to 8.

G1 items 1–3 and G3's measurement are not cut.

**Other conditions:**
- Hardware days are arranged by the maintainer when needed.
- The feature freeze stays at the end of January.

## 3. erg

- Finishing the real robot and walking with a policy learned on it by 2027-02-21 is a stretch goal.
- What must be done:
  - in the simulator, both the per-leg and the whole-body learned policies walk with the servo model identified on the
    bench;
  - one leg's motion is checked with the parts once they arrive.
- The decision to buy the parts in February (`2026-12-09-erg-parts-in-february.md`) is unchanged.
- erg proposes new dates for milestones M4–M8 to match this.

## 4. stokes and dyne

- dyne's G2 comparison is part of stokes's prediction comparison.
- stokes proposes how it joins the first prediction comparison of
  [`2026-12-11-effect-studies-first-comparisons.md`](2026-12-11-effect-studies-first-comparisons.md).

## 5. How it is carried out

- Before building, each item's issue states its hypotheses, measures, what it is compared with, and its pass conditions.
- Every one to two weeks, the maintainer's side checks the coordinator's understanding of dyne's intent and progress,
  in the same question form as on 2026-12-18.

Written by the coordinating agent (an AI assistant, Claude Code) from the maintainer's message of 2026-12-18.
