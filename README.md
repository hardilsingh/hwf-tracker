# HWF · Tracker

Engineering tracker for the **Happy Workforce hiring platform — database foundation overhaul**.

> **Tracking only — no application code.** Code lives in
> [`thescopematters/fork_rrapis`](https://github.com/thescopematters).

## 🚦 Delivery status — MERGED, ALL-IN-ONE, READY TO DEPLOY

**Everything is in one branch: `hiring-improvements`** — board normalization P0–**P5**, the performance sweep (M5), the EAV index, and the security fix. A single deploy runs the whole migration automatically.

| | |
|---|---|
| ✅ **Deploy** | branch **`hiring-improvements`** (PRs #34 board · #35 perf · #36 P5 all merged) |
| ⚙️ **On boot** | `migrate` backfills your board data into the typed tables **then drops `company_view_groups`** (0015 backfill runs before the 0018 drop → **no data loss**); `bootstrap` rebuilds membership |
| 🧪 **Verified** | fresh old-schema import → migrate+bootstrap → table dropped, `boards=15 groups=26 members=638`, reconcile clean, board renders identically |
| ⚠️ **One-way** | the drop is on the first deploy; no `BOARD_READ_SOURCE=legacy` rollback afterwards. Tag the release first. |

**Deploy = merge `hiring-improvements` → production. That's it — no manual DB steps.**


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
