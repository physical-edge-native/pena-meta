# dyne: move the twin to biot and implement the library first; documentation later

- Date: 2026-12-13
- Decided by: the maintainer. Relayed in the daytime session; this record was written by the coordinating agent (an
  AI assistant, Claude Code).
- Affects: dyne, biot (new), erg and phot (they use parts that move), stokes (uses Dyne's solvers)
- Changes: the order of dyne's work in `2026-12-11-effect-studies-first-comparisons.md` (decision 3) and
  `2026-12-11-dyne-as-partitioning-library.md` (decision 4)
- Maintainer's words: "dyneについて、文書は今どうでもいいから、早くデジタルツインの別リポジトリへの移管と、ライブラリの
  実装を進めてほしい。"

## Decisions

1. **dyne's order of work is now:** (1) move the digital twin to the new repository **biot**; (2) implement the
   library (the common form of splitting and the splitting prototype: heat, waves and a small neural network through
   the same mechanism, on the ESP32 boards on hand and a PC's CPU). These two run first and may run side by side.
2. **Documentation waits**: README, the docs site and its Japanese pages (dyne#222, dyne#229) are not worked on until
   the library exists. dyne#229 stays open and unmerged.
3. **The ESP32 energy measurement** (dyne#247, firmware merged in dyne#311) keeps its slot on the next hardware day,
   because the effect studies need it; it does not block (1) or (2).
4. **The move itself** follows `2026-12-11-dyne-as-partitioning-library.md`: what moves is listed in dyne's
   `CLAUDE.md` ("デジタルツインの部分"); `node-esp32` stays in dyne; the environment export (USD, MJCF) moves with its
   frame (Z up) and units (metres) unchanged; erg and phot keep their pinned dyne commits until they move their pins
   in their own issues. The contract owner in `contracts.md` changes when biot's first release of the export exists.

## What follows

- The maintainer creates the empty public repository `physical-edge-native/biot` (members cannot create repositories).
- dyne's agent plans the move in a dyne issue (the exact list of files and crates, and how history is kept), and
  starts the library implementation in parallel.
