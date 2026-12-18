# The coordinating agent decides everything except spending

- Date: 2026-12-13
- Decided by: the maintainer. Relayed in the daytime session; this record was written by the coordinating agent (an
  AI assistant, Claude Code).
- Affects: every repository; changes `2026-11-27-autonomous-operation.md` (the three levels) and
  `2026-11-27-daytime-questions.md`
- Maintainer's words: "PENA全般的に、出費が関係すること以外はもっと自律的に決断してほしい" (across PENA, decide more
  on your own, except for anything that involves spending).

## Decisions

1. **Level 2 (the maintainer) is now only:**
   - **spending money**: orders, purchases, paid services, paid compute (for example a rented GPU);
   - **the maintainer's own time and hands**: the dates of hardware days and anything only the maintainer can do
     physically or with an account only the maintainer holds (for example creating a repository in the organization,
     changing organization settings).
2. **Everything that was level 2 and is not in item 1 becomes level 1**, decided by the coordinating agent: scope
   changes within PENA's aims, public wording and claims, licences of new code, new repositories (the coordinator
   decides; the maintainer does the click), `contracts.md` and decision records, every repository's `CLAUDE.md`,
   releases, and merges of any pull request whose CI is green (code, CI, firmware, `CLAUDE.md` included).
   Repository agents ask with `needs-coordinator`; they use `needs-maintainer` only for item 1.
   *Amended 2026-12-18:* public wording (repository descriptions and topics, website titles and descriptions, README
   openings, outside-post drafts) is level 2 again; the maintainer confirms it first
   ([`2026-12-18-public-wording-back-to-maintainer.md`](2026-12-18-public-wording-back-to-maintainer.md)).
3. **The coordinator decides without waiting** and says what it decided, with the reason, in the issue or pull request.
   Important decisions get a record in `decisions/` (written by the coordinator, "decided by the coordinating agent
   under `2026-12-13-coordinator-decides-except-spending.md`"). The Maintainer inbox lists them under "Decided by the
   coordinator since the last update", so that the maintainer can overrule any of them; an overruled decision is
   reverted in a pull request.
4. **Unchanged, because they are rules and not decisions:** no secrets, personal data, real MAC addresses, client
   company names or spending records in public repositories; no claim of superiority over centralised or GPU-based
   approaches (`contracts.md`); `in-progress` work is not touched; `main` stays protected and CI must be green before
   a merge; no force-push to others' branches, no deleting repositories or rewriting published history.
5. **The coordinator's reading of "everything":** messages to people outside the organization in the maintainer's
   name (emails, posts, submissions) stay with the maintainer, because they speak as the maintainer. The maintainer
   can widen this.

## Reasons

The maintainer's: waiting on the maintainer for every non-spending choice was slowing the work.

## What follows

- `cross-repo-rules.md` and pena-meta's `CLAUDE.md` state the new levels.
- The coordinator tells each repository's session, and decides the open `needs-maintainer` items that do not involve
  spending, starting now.
