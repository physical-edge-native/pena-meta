# New activations in `.dynm`: ELU, LeakyReLU and output clipping with fixed parameters

- Date: 2026-12-01
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: dyne (owner of `.dynm` and `mlp-actor`), erg (user)
- Issue: physical-edge-native/pena-meta#33 (for physical-edge-native/dyne#201, step 2)

## Context

Policies from common robot-learning code use ELU (Isaac Lab's default actor) or LeakyReLU and often clip the action
output. `.dynm` version 1 and `mlp-actor` know only `none`, `Tanh`, `Relu` and `Sigmoid`, so such policies must be
retrained before they can run on a device. `.dynm` and `mlp-actor` are contracts between dyne and erg. This is
part of goal 3 of Dyne's goals for 2027-02-21 (dyne#205).

## Decision

Option 3: **fixed parameters only, staying at `.dynm` version 1.**

- New activation codes for ELU with α = 1 and LeakyReLU with α = 0.01; other values of α are rejected by the importer.
- Clipping of the last layer's output, with its bounds in a small header; no change to the layout of existing files.
- If a real policy later needs another α, option 1 (a per-layer parameter block, still version 1) is proposed here.

## Conditions

- Existing `.dynm` files and every pinned CRC (model D, models E, `bench-c5/expected.txt`) stay unchanged.
- LeakyReLU and Clip are bit-exact with the Python reference. ELU (which uses `exp`) is bit-exact between the full
  and small builds and across Linux, macOS and Windows, and within a tolerance of onnxruntime stated before the check.
- Old readers reject the new codes with an error instead of computing wrongly.
- erg confirms that its exported policies still load and give the same actions. erg's current policies use ReLU and
  are not otherwise affected.
- Implemented before Dyne's feature freeze at the end of January 2027.

## Options considered

1. Stay at version 1 with a per-layer parameter block (general, but the layout and contract text change).
2. `.dynm` version 2 with a parameter block and an output-clip record (cleanest; every reader handles two versions).
3. **Fixed parameters only — chosen** (smallest change to a contract erg depends on; covers the common defaults).
4. Decline, and document that such policies must be retrained with ReLU or Tanh.

## What follows

- dyne implements it under dyne#201. Once the format change is merged in dyne, a separate pena-meta pull request
  updates the `.dynm` row of `contracts.md` (the version stays 1; the list of activation codes grows), because one
  pull request changes only one repository.
- erg moves its pin in its own issue when it needs the new activations.
