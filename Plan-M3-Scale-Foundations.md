# Plan: M3 Scale Foundations

**Status:** planned, not started. **Depends on:** [[M1|Plan-M1-First-Playable]]. **Leads to:** [[M5|Plan-M5-Multi-Nation-World]].

M3 makes the engine ready for a world the size of a modern football management game, before that world exists. It follows the [[scale assumption|Assumptions-and-Decisions]]: tiered simulation detail, a hot/cold split, compact storage, incremental saves, virtualised grids, and a large-world benchmark. M3 changes how the game runs, not what the player can do. Every change is measured against the large-world targets.

## Targets

From [[Architecture and Database|Architecture-and-Database]], on the reference machine:

| Metric | Today's world (68 clubs) | Large world (40 nations, 3k clubs, 300k people, 6 full nations) |
|---|---|---|
| One full-detail match | ≤ 5 ms | ≤ 5 ms |
| Non-match day | ≤ 30 ms | ≤ 300 ms |
| Week with a full round | ≤ 300 ms | ≤ 3 s |
| Save size, new career | ≤ 10 MB | ≤ 400 MB |
| Save growth per season | ≤ 6 MB | ≤ 60 MB |
| Memory | ≤ 400 MB | ≤ 2.5 GB |
| UI thread blocked | never > 50 ms | same |

Where we stand: a mid-season save of today's world is about 535 ms in all, of which the game waits 229 ms for the snapshot ([[S3c|Slice-S3c-Match-Centre]]). Every row is written every time.

## Slices

### M3a: Large-world generator and benchmark (first, so every later slice is measured)

- `WorldGenerator` gets a **synthetic large world**: many nations with their own pyramids, about 3k clubs and 300k people. The nations are placeholders until M5 gives them their own rules.
- `benchmark --large` reports every target above, and CI runs a shorter version (one season).
- At first it fails most targets. The failures say which slice matters most.

### M3b: Simulation detail levels

- Each competition runs at **Full** (the match engine and full AI), **Light** (`QuickResultModel`: Poisson goals from team strength, and only goal, card and injury events, so tables, bans and injuries still work) or **Dormant** (people age and contracts expire; no fixtures).
- AI markets, development and staff run in a cheaper form outside Full nations.
- The player's nation is always Full. Choosing nations comes in M5.
- Same seed, same world at every detail level (determinism tests at each).

### M3c: Hot and cold data, and compact storage

- **Cold history** leaves memory: match events older than the current season, finished season tables, old transfers, finance years and career history live in SQLite and are read through query services by history screens.
- **Compact hot state**: attributes as bytes (already), hot loops over arrays instead of lists of objects where profiling shows it matters, strings interned.
- Memory measured per 100k people.

### M3d: Incremental saves

- Entities carry a **dirty flag**. A save copies the previous slot (SQLite backup API) and writes only changed rows; cold history is appended once and never rewritten.
- The snapshot (the part the game waits for) shrinks to the changed rows.
- The read-back check verifies the changed tables and the world hash.
- Fallback: a full save when there is no previous slot or it fails its check.

### M3e: Searching 300k people

- A **search service** with indexes on name, position, age, nationality, club and value, returning pages.
- Every grid is virtualised (only visible rows are created). Scouting search answers within 100 ms on the large world.
- Search results respect scouting knowledge (M2c), if M2 is done.

### M3f: Parallel simulation

- Independent work runs in parallel with deterministic results: matches already do; next the AI market per nation, development, and Light results.
- Determinism tests compare serial and parallel runs every day.

## New acceptance criteria

**AC-60 Large world meets targets.** *Given* the synthetic large world, *when* `benchmark --large` runs, *then* every metric in the table above is within target on the reference machine (by the ×2.5 factor).

**AC-61 Detail levels are deterministic.** *Given* the same seed, *when* the world runs twice at each detail level, serial and parallel, *then* every daily world hash matches.

**AC-62 Light results are plausible.** *Given* a Light competition, *when* a season runs, *then* goals per game, home advantage and the spread of points are within the same bands as Full competitions.

**AC-63 Cold history is complete.** *Given* a career of several seasons, *when* a history screen asks for an old match, table or transfer, *then* it gets the same data the season produced, read from cold storage.

**AC-64 Incremental save equals full save.** *Given* a world saved incrementally after a week of play, *when* it loads, *then* its hash equals a full save of the same world, and the snapshot took less time than a full one.

**AC-65 Search is fast.** *Given* 300k people, *when* the player searches with any filter, *then* the first page shows within 100 ms.

## Exit checklist

- AC-60 to AC-65 pass; earlier criteria still pass.
- Golden saves from M1 on load (cold history is migrated out of old saves).
- Today's world is no slower than before M3.

## Risks and open questions

- Is a synthetic large world realistic enough to benchmark? Club and player counts are easy; the AI market's behaviour at that size is the risk.
- Dirty tracking touches every setter. A source generator, or tracking at entity-list level, may be needed to keep it safe.
- The order of M3 and M2 is open: both follow M1. M3 first makes M2's new state cheaper to add correctly.
