# HWF · Tracker

Engineering tracker for the **Happy Workforce hiring platform — database foundation overhaul**:
a phased, reversible normalization of the data layer that powers the hiring boards, driver records,
and reporting.

> **This repo holds tracking only — no application code.** The code lives in
> [`thescopematters/fork_rrapis`](https://github.com/thescopematters) on the branch
> `feature/normalize-board-model`. Each issue here links to the real commits/PRs there.

## 🔗 Quick links

| | |
|---|---|
| 📋 **Board** | https://github.com/users/hardilsingh/projects/1 |
| 🗂️ **Issues** | [all issues](../../issues) · [milestones](../../milestones) |
| 🏷️ **Filter** | [epics](../../issues?q=is%3Aissue+label%3Aepic) · [stories](../../issues?q=is%3Aissue+label%3Astory) · [tasks](../../issues?q=is%3Aissue+label%3Atask) · [bugs](../../issues?q=is%3Aissue+label%3Abug) |

## Why this work

The current database conflates three things that should be separate, which slows every new feature
and risks bugs as the platform grows:

1. **Boards, sub-boards and groups share one self-referential table** with no real relationships.
2. **Driver fields live in a generic catch-all table** (an EAV), which is untyped and slow to query
   at scale.
3. **A driver's identity is split across four overlapping tables.**

We're moving to a proper relational schema — done in small, reversible stages, each **verified
against a copy of production data** so the live system keeps working the whole way through.

## How the work is structured

- **Epics** = the four milestones (`M1`–`M4`), tracked as GitHub Milestones with progress bars.
- **Stories** = the phases within a milestone (e.g. Milestone 1 → phases P0–P5).
- **Tasks** = the granular implementation steps under each story (every step is tracked, so the real
  depth of the work is visible).
- **Bugs** = defects found along the way.

## Program roadmap

| Milestone | Scope | Status |
|---|---|---|
| **M1 — Hiring boards & membership** | Replace the self-referential board table with typed `board_boards` / `board_groups` + a materialised `board_memberships` relation | 🚧 In progress |
| **M2 — Status + driver fields → typed columns** | Move high-value driver fields out of the EAV into typed columns | ⏳ Planned |
| **M3 — Unified driver identity** | Consolidate the four person tables into one canonical identity | ⏳ Planned |
| **M4 — Shared board templates** | De-duplicate the per-department board trees | ⏳ Planned |

### Milestone 1 — phases

| Phase | What it delivers | Status |
|---|---|---|
| **P0** | Safety harness + production-data snapshot (the invariant every phase is checked against) | ✅ Done |
| **P1** | Typed `board_boards` / `board_groups` tables + reversible backfill | ✅ Done |
| **P2** | Dual-write — mirror every legacy change into the new tables | ✅ Done |
| **P3** | Switch reads to the new tables + materialised, indexed membership | 🚧 In progress |
| **P4** | Membership rules as real foreign keys + fast grouped-count queries | ⏳ Planned |
| **P5** | Retire the legacy table (after a production bake-in) | ⏳ Planned |

## How we protect the live system

- **Nothing changes all at once** — expand → migrate → verify → retire.
- **Every change is a versioned, reversible database migration** with a tested rollback.
- **Proven against real data** — an automated check confirms every board's driver counts match
  *exactly* before and after each phase; a phase that changes any number is rejected.
- **Operations stay live** — the hiring dashboard and driver application keep working throughout.

## Labels

`epic` · `story` · `task` · `bug` · `phase:0`–`phase:5` · `area:backend` · `area:admin` · `area:db` · `blocked`

---

<sub>Tracking for a freelance engagement. Progress updates land here as each task closes.</sub>
