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

## Results

*Filled in after the slice is verified. See the bottom of this page.*
