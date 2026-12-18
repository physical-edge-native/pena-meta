# Dyne's users, training as well as inference, and how vision-language and image models are treated

- Date: 2026-12-18
- Decided by: the maintainer (shared in the daytime session; recorded by the coordinating agent, an AI assistant)
- Affects: dyne, stokes, phot, gauss, erg, gal
- Related: `2026-12-11-dyne-as-partitioning-library.md`, `2026-12-18-dyne-structure-and-placement-goals.md`

## 1. Who Dyne is for, and what they split

Dyne's intended users cannot own the most expensive GPUs: student groups, start-ups and similar teams. What they want
to split over cheap GPUs, CPUs and microcontrollers is not only physics simulation but also the **training and the
inference** of Physical AI models of three kinds:

- **prediction models**: what happens next (airflow, heat, the movement of people and objects);
- **observation models**: what the state is now (the state of a site, from its sensors);
- **control models**: how a robot moves.

## 2. The current state, as understood

Dyne's results so far and its goals for 2027-02-21 centre on splitting physics simulation and splitting the
inference of trained models. Splitting training over several devices is not among them. (Dyne can already continue
training a small dense network on one microcontroller, `crates/mlp-train-actor`, but not split one training run over
several devices.)

## 3. What is asked now (no change to the 2027-02-21 goals or the end-of-January feature freeze)

1. For each of the three kinds of model, a table of what Dyne can and cannot do today for training and for inference,
   split over cheap GPUs, CPUs and microcontrollers.
2. A research note in dyne's `docs/research/` on splitting training: how gradients and parameters are held, memory,
   traffic, whether bit-exactness can be kept, and prior work, with sources.
3. Whether something small can be shown by 2027-02-21 (for example, a small model that exchanges values only with its
   neighbours, trained split over a few CPUs), with a proposal and an estimate. Whether it is added to the goals is
   decided by the maintainer after seeing the proposal.

## 4. Vision-language models, vision-language-action models, image models and language models

- A vision-language model (VLM) is treated as an observation model, and a vision-language-action model (VLA) as a
  control model (the mainstream form today).
- **Until 2027-02-21** they are treated as what structure-aligned models are compared with, not as something Dyne
  splits and runs.
- **After 2027-02-21**, a partial split that follows the placement is a candidate study in phot, gauss and erg:
  - a VLM encodes each camera's image near that camera and combines the encodings centrally;
  - a VLA keeps the whole-body decision central and runs each leg's or arm's motion on that part's microcontroller.
- Image models such as SAM (a model that segments images) are treated in the same way, as parts of an observation model.
- Large language models (LLMs) have no spatial placement and are none of the three kinds of Physical AI model, so they
  are out of scope.
