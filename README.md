# HWF · Tracker

Engineering tracker for the **Happy Workforce hiring platform — database foundation overhaul**.

> **Tracking only — no application code.** Code lives in
> [`thescopematters/fork_rrapis`](https://github.com/thescopematters).

## 🚦 Delivery status — MERGED & READY TO DEPLOY

**Milestone 1 (board normalization P0–P5)** and **Milestone 5 (database performance)** are **code-complete, verified, and merged.**

| | |
|---|---|
| ✅ **Deploy this now** | branch **`hiring-improvements`** (PRs #34 board + #35 perf merged in) |
| ⏳ **Deploy after it bakes** | PR **#36** — drops the legacy table (the only irreversible step) |
| 🛟 **Rollback lever** | `BOARD_READ_SOURCE=legacy` (works until #36 is merged) |

**Deploy sequence:**
1. Merge `hiring-improvements` → production. Migrations create/backfill the typed tables; `bootstrap` rebuilds membership + rules; the board reads the new tables with fast `GROUP BY` counts by default, while **dual-write keeps `company_view_groups` current** for instant rollback.
2. Let it **bake** — verify `python manage.py board_reconcile_membership` shows no drift on the new read path.
3. **Then** merge PR **#36** to drop `company_view_groups`.

Verified: 227+ tests green; board confirmed end-to-end in the browser; migrations reversible; snapshot invariant identical at every phase.

## What shipped

**M1 — Hiring boards & membership (P0–P5)**
- Typed `board_boards` / `board_groups` replace the self-referential `company_view_groups`
- Reversible backfill → dual-write → read cutover → materialised `board_memberships` → fast `GROUP BY` counts → relational `board_node_status_rules` (FKs replace raw status ids in JSON)
- **P5** drops the legacy table (gated PR #36)

**M5 — Database performance**
- `cf_entity_values` covering index + 4 redundant dropped
- N+1 fixes across board / employee / cf / automation / activity / policy / file / company / driver-updates
- Membership fresh on every status write; search single-`EXISTS`; timeline bounded; ack memoization; **security:** sanitizer strips `<script>` content
- Fast paths on by default (byte-identical to legacy, e2e-verified)

## The road ahead (not started)

| Milestone | Scope |
|---|---|
| **M2** — Status + driver fields → typed columns | move high-value driver fields out of the EAV |
| **M3** — Unified driver identity | consolidate the 4 overlapping person tables into one |
| **M4** — Shared board templates | de-duplicate the per-department board trees |

## Labels

`epic` · `story` · `task` · `bug` · `perf` · `phase:0`–`phase:5` · `area:backend` · `area:admin` · `area:db`

---

<sub>Freelance engagement. Board: 82 done / 6 open (deploy-time + M2–M4 roadmap).</sub>
