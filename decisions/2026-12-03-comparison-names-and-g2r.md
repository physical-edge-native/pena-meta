# Names of the comparisons, and where the comparison of learned and classical control lives

- Date: 2026-12-03
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: erg, gal, gauss, stokes, phot
- Related: `2026-12-02-evaluation-repositories-and-erg-comparison.md`, erg#139, phot#2

## Context

Two questions are being checked across the repositories, each in three settings:

- **G1**: does splitting the computation (per-leg, per-region or per-device models that exchange values with their
  neighbours, with a small model above them) lower what one central computer, and its GPU, must carry, at the same
  task performance?
- **G2**: does a classical part (a controller, a solver or a map) with a small learned correction need less training
  and a smaller model than an all-learned model, at the same task performance?

The settings were named R (robot control) and P (field prediction). The perception comparison set up in phot on
2026-12-02 had no name, and was missed in one progress summary because of it.

## Decisions

1. **Names**, with their homes:

   | Name | Setting | Repository |
   |---|---|---|
   | G1-R | split versus central control of a quadruped (erg's size first) | gauss |
   | G2-R | all-learned policy versus a classical controller plus a learned correction | erg now; gal later (item 2) |
   | G1-P, G2-P | field prediction: a swarm of local models with a small global model; classical solvers where the field changes slowly | stokes |
   | **G1-S** | perception (**S** for sensing the state of a space): on the robot from its own sensors, by devices in the space handed to the robot, or both; robot-side computation (and GPU) at the same task success | phot |
   | **G2-S** | perception: an all-learned model versus a classical map (for example an occupancy or distance-field map built from fixed sensors) with a learned correction | phot |

2. **G2-R stays in erg until the experiments erg needs for its own design choice are done** (which control structure
   erg uses on the robot; erg#139). After that, the comparison as a general evaluation (more bodies, sizes or arms)
   **moves to gal**, which cites erg's runs at a pinned commit. erg's own results and code stay in erg.
3. Until 2027-02-21, stokes and phot (G1-P, G2-P, G1-S, G2-S) hold research and design only, as decided on
   2026-12-02. Progress reports list each of the six comparisons on its own line.

## Options considered

- For G2-R: keep it in erg for good; move it to gal now (experiments would wait until after 2027-02-21, and erg's servo
  model would have to be pinned in gal first); **erg first, gal after erg's design choice — chosen**.
- For the perception names: other letters (O for observation, V for vision) were set aside; perception here is not
  limited to vision, and O reads like a zero.
