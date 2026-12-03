# Coordinator's answers recorded: message values outside the entropy bonus, the walking check against erg, and the ROS 2 release

- Date: 2026-12-04 (answers given 2026-12-03 and 2026-12-04, Japan time)
- Decided by: the coordinator (level 1), within agreed plans. To be confirmed by the maintainer by merging this record.
  This record was written by the coordinating agent (an AI assistant, Claude Code).
- Affects: erg, gauss, dyne-ros; any later repository with a split form
- Related: erg#140, erg#147, gauss#28, gauss#32, gauss#25, gauss#50, dyne-ros#2, dyne-ros#5

## 1. Learned message values are kept out of the entropy bonus (erg and gauss)

**Context.** In the split form, each part's policy outputs learned message values that are sent to its neighbours.
Both repositories clip these values to [-1, 1] before sending. Extra noise on a clipped value costs nothing, so the
entropy bonus of the policy-gradient training pushes their noise up without limit (gauss: standard deviation from 1
to about 31 in 525 updates, gauss#28; erg: from 0.10 to 0.55–0.77 in 1.5 M steps, erg#140).

**Rule.** In a split form, learned message values are **not** part of the entropy bonus. Joint commands (or
corrections) keep it, and the central form is unchanged. gauss applies this since gauss#32, erg since erg#147.

- Other clipped outputs that are the same in both forms (erg's clock correction) stay in the bonus for now, with
  their noise logged in every run; taking them out needs a design-record entry first, because it changes both forms.
- Comparisons trained before the rule (erg#84, erg#93) are re-run with the same seeds and budget before their
  split-versus-central numbers are reported.
- A new repository with a split form starts from this rule.

## 2. The walking check against erg (K3): gauss measures its side under a written, provisional reading

**Context.** gauss's check plan (gauss#50) compares how often a policy at erg's size reaches a commanded velocity
with erg's own result (K3). erg has no final central policy yet, and "within 20 % of the command" is defined only in
words, which is not meaningful for command components near zero (gauss#25).

**Answer.** gauss measures its side now, under this reading, written into the check plan before any number is
taken: a command counts as reached if, after 10 s without a fall, each component of the mean velocity (forward,
sideways, turn) is within 20 % of the commanded value, or within 20 % of the largest command for that component,
whichever is larger.

- Because no part of a command exceeds the largest command, this reading is in effect a **fixed tolerance** per part
  (0.046 m/s forward, 0.024 m/s sideways, 0.16 rad/s turning), loose for small turns (found by gauss, gauss#61).
  gauss reports it next to a relative reading (20 % of the commanded part, with a floor of 5 % of the largest
  command) until erg answers.
- This is **gauss's provisional reading, not erg's pass condition**. K3 against erg stays pending until erg has a
  central result evaluated the same way.
- The coordinator asked erg in a `cross-repo` issue (erg#163) to adopt the reading or give its own; gauss keeps its per-command
  means, so erg's reading is a re-computation, not a re-run.

## 3. dyne-ros targets ROS 2 Jazzy, with the same tests on Lyrical

The bridge targets Jazzy (Ubuntu 24.04, supported to May 2029) and runs the same tests on Lyrical (to May 2031) in
CI, using only packages released for both. This does not change Dyne's contracts. Details are in dyne-ros's design
record (`docs/design/2026-12-01-topics-and-messages.md`, dyne-ros#5).

## Reasons

- The entropy rule fixes a failure that both repositories found independently; writing it once keeps a later split
  form from repeating it, and keeps erg's and gauss's comparisons on the same footing.
- Measuring gauss's side of K3 now costs about 1 CPU hour and changes no contract; keeping the reading provisional
  leaves erg's pass condition to erg.
- Jazzy is where most users are; testing on Lyrical as well costs one CI job.
