# First Implementation Slice (S1): Core Simulation, Headless

## Goal

Prove the expensive-to-reverse foundations before building any UI on top of them:

- deterministic simulation
- a daily calendar pipeline
- one match-event stream that drives everything derived from it
- idempotent rollover
- a multi-season world that stays plausible

Everything runs from the headless runner and the test suite. There is no desktop window yet.

## Scope

| In | Out (later slices) |
|---|---|
| Solution layout: `Clubhouse.Core`, `Clubhouse.Headless`, `Clubhouse.Tests` | Desktop app (S3), SQLite saves (S2) |
| Deterministic PRNG streams, typed IDs, `GameDate` | Staff hiring UI, delegation (S1b) |
| Fictional world generator: 1 nation, 3 divisions (20/24/24), 68 clubs, ~1,900 players, ~70 managers | Transfers between clubs, stadium projects (S1c) |
| Daily pipeline: fixtures, matches, monthly wage runs, central income, season rollover | Board dismissal (S1b) |
| Match engine: possession/chance model, tactics (formation, pressing, tempo, line), fatigue, fouls, cards, injuries, goals, all as `MatchEvent`s | Live-match command input (S3) |
| Derived from events: stats, commentary text, discipline (bans), injuries | |
| League tables with configurable tie-breakers. Table-from-results rebuild check | |
| Season rollover: honours, promotion/relegation, budgets by division, fixture generation, contract expiry and AI renewals, retirements, youth intake, ageing and development | |
| Operation ledger and canonical world hash | |
| Headless commands: `simulate --seasons N --seed S`, `benchmark`, `match` (prints one match's commentary) | |

## Expected behaviour

- `clubhouse-headless match --seed 7` prints one full-detail match as text commentary with a stats block. Running it again with the same seed prints the same text.
- `clubhouse-headless simulate --seasons 3 --seed 42` prints each season's final top/bottom of every division, the promoted and relegated clubs, and a final world hash. The same seed gives the same hash.
- `clubhouse-headless benchmark --seasons 20` prints:
  - time per match
  - time per day
  - time per week
  - time per season
  - peak working set
  - plausibility checks: division sizes, fixture completeness, squad sizes, population drift, finances

## How to verify on Windows

Prerequisite: the .NET 10 SDK (`winget install --id Microsoft.DotNet.SDK.10 --source winget`).

```powershell
cd F:\src\build-me-a-team
dotnet build -c Release
dotnet test -c Release                                   # unit + acceptance tests
dotnet run -c Release --project src/Clubhouse.Headless -- match --seed 7
dotnet run -c Release --project src/Clubhouse.Headless -- simulate --seasons 3 --seed 42
dotnet run -c Release --project src/Clubhouse.Headless -- benchmark --seasons 20 --seed 1
```

Acceptance tests covered in S1:

- AC-01 (season completes, table = rebuilt table)
- AC-02 (promotion/relegation, sizes constant)
- AC-03 (rollover idempotent)
- AC-04 (next season fixtures)
- AC-05 / AC-06 (division economics)
- AC-26 (determinism, seed level, without saves yet)
- AC-28 (20-season plausibility)

## Results (verified 2026-12-06)

Code is on branch `feature/s1-core-simulation`, commit `5dd38f4`.

Verified on the development machine: Ryzen 7 5700X, 64 GB, Windows 11, .NET SDK 10.0.404, Release build.

### Tests

**24 of 24 pass** (`dotnet test -c Release`, about 6 s).

| Group | Tests |
|---|---|
| Random-number generator | Determinism, independence of streams, uniformity |
| Fixtures | Complete double round-robin for 20 and 24 clubs, one game per club per round, dates in order and inside the season, deterministic |
| League table | Points/GD/GF ordering, head-to-head on a hand-checked scenario, stable drawing of lots |
| Match engine | Same seed gives the same events; score, stats and commentary agree over 50 matches; goal rate plausible; high pressing gives more shots and fouls and lower end fitness; live substitution at half-time; violent conduct, second-yellow and five-yellow bans |
| Acceptance criteria | AC-01, AC-02, AC-03 (rollover re-run: identical hash, no duplicate payments, fixtures or movements), AC-03b (one wage run per club per month), AC-04, AC-05, AC-06, AC-26 (parallel and serial simulation give identical daily hashes), AC-28 (20 seasons, no plausibility problems) |

### Determinism

`simulate --seasons 3 --seed 42` gives world hash `098E5F64183CE512` on repeated runs.

### Benchmark

`benchmark --seasons 20 --seed 1`:

| Metric | Measured (dev machine) | ×2.5 reference estimate | Target (reference) |
|---|---|---|---|
| Match, instant, serial | 0.27–0.36 ms | ~0.9 ms | ≤ 5 ms ✅ |
| Non-match day | avg 0.23 ms, p95 0.41 ms | ~1 ms | ≤ 30 ms ✅ |
| Match day (full round, parallel) | avg 1.9 ms, p95 5.2 ms | ~13 ms | — |
| Week | avg 3.1 ms, p95 9.5 ms | ~24 ms | ≤ 300 ms ✅ |
| Season | avg 0.17 s, max 0.32 s | ~0.8 s | ≤ 10 s ✅ |
| 20 seasons | 4.1 s | ~10 s | — |
| Peak working set | 119 MB | — | ≤ 400 MB ✅ |
| Save/load, save size | not measured (S2) | — | — |

### 20-season plausibility

| Check | Result |
|---|---|
| Division sizes | Constant |
| Fixture lists | Complete every season |
| Squads | Between 24 and 29 players |
| Player population | 1,768 → 1,856 (+5%) |
| Goals per game | 2.3–2.8 |
| Clubs in debt | None beyond the limit |
| Managers | Every club has one |

### Problems found and fixed during verification

- **Rollover skipped without listeners.** The season rollover ran only when something subscribed to the event. `?.Invoke(Run())` skips evaluating its argument when there are no subscribers. It now always runs, and the acceptance tests caught it.
- **Calibration.** Goals per game were 3.5 and are now about 2.5. Player population drifted +26% and is now about +5%. Free agents never left the game and now drop out. Clubs only ever gained money, so placeholder operating costs were added.
- **Runaway debt.** A relegated club reached £140m of debt because renewals kept top-flight wages. Renewals now use the club's current division rate and respect the wage budget. A debt check is now part of the plausibility suite.

### Known limits and next tuning items

- **Ability creep.** The average best-XI ability rises slowly: +1.0 in tier 1 and +1.6 in tier 3 over 20 seasons. Development and decline need rebalancing; add a drift limit to the plausibility checks.
- **Clubs rarely get into financial trouble.** The board and finance game in S1b needs more pressure: a real staff wage bill, transfer spending, construction costs.
- **Placeholders.**
  - The operating-cost line (22% of revenue) stands in for staff wages until staff are modelled in S1b.
  - Managers are fixed. AI sacking and hiring arrive in S1b.
- **No home/away streak check.** The fixture generator does not yet guarantee "no more than 2 consecutive home or away games", and no test checks it.
- **No save files yet.** Finished seasons' fixtures and events are dropped from memory at the new season. Season summaries are kept. Cold storage arrives with SQLite in S2.

## Next slice

S2 (SQLite persistence, atomic saves, recovery, command journal, replay), alongside S1b (staff, delegation, board, career). Both build on the ledger and world hash proven here.

S1b is done: see [[Slice S1b: Club Control|Slice-S1b-Club-Control]]. It replaced the operating-cost placeholder with real staff wages plus running costs, and added AI manager sacking and hiring.
