# Equipment inventories: one per repository, read before planning hardware work

- Date: 2026-12-02
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: all repositories with hardware work (dyne, erg, and later others), the coordinator

## Context

A hardware procedure written on 2026-12-02 assumed an ESP32-S3 board (XIAO ESP32S3) that the maintainer does not have,
because the benchmark's configuration had been written for that board and nobody checked the equipment list. The only
list was dyne-private's `docs/2026-11-19-inventory.md`, which the cloud agents did not read. Equipment bought for erg
had no list at all.

## Decision

1. **Each repository keeps its own equipment list in its private repository** (`<repository>-private`, for example
   dyne-private and erg-private): what was bought for that repository, how many, its state and where it is kept
   (in general terms such as "home"). Equipment is listed where it was bought for; another repository that uses it reads
   that list instead of copying it.
2. **No prices, shops, addresses or real MAC addresses** in these lists. Spending stays in the local-only repositories.
3. **Before writing a hardware procedure, planning a hardware day, or writing configuration that assumes a part,
   agents read the relevant equipment lists** and do not assume anything that is not listed. If something is missing,
   they say so ("must be bought" or "use this instead") and ask the maintainer.
4. Agents keep the lists current when parts are ordered, arrive, break or are used up, from what the maintainer reports;
   the maintainer checks the counts after hardware days.
5. The agents of dyne and erg, and the coordinator, have their private repositories attached so that they can read the
   lists.

## Options considered

- One list for the whole organisation (simpler to read, but mixes what was bought for which project).
- **One list per repository, read across repositories — chosen.**
