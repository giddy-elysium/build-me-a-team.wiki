# Application Architecture and Database Design

## Module boundaries

```
┌─────────────────────────┐   ┌──────────────────────────┐
│ Clubhouse.Desktop       │   │ Clubhouse.Headless       │
│ Avalonia views + MVVM   │   │ CLI: simulate, benchmark,│
│ (no game rules)         │   │ replay, validate saves   │
└──────────┬──────────────┘   └────────────┬─────────────┘
           │ commands / queries             │
┌──────────▼────────────────────────────────▼─────────────┐
│ Clubhouse.Core  (no UI, no DB, no I/O, no clock)        │
│  Domain/      entities, typed IDs, World aggregate       │
│  Calendar/    GameDate, scheduler, daily pipeline        │
│  Competition/ rules, fixtures, tables, rollover          │
│  Match/       engine → MatchEvent stream → derived stats │
│  Club/        finance, staff, delegation, stadium        │
│  Board/       expectations, confidence, dismissal        │
│  Career/      manager, jobs market, reputation           │
│  Ai/          rival club decisions                       │
│  Generation/  fictional starting database generator      │
│  Random/      deterministic PRNG streams                 │
│  Persistence/ ISaveStore abstraction + snapshot DTOs     │
└──────────────────────────┬──────────────────────────────┘
                           │ implements ISaveStore
┌──────────────────────────▼──────────────────────────────┐
│ Clubhouse.Data   SQLite: schema, migrations, save slots, │
│                  atomic write, integrity checks          │
└─────────────────────────────────────────────────────────┘
Clubhouse.Tests  — unit + Given/When/Then acceptance tests against Core (+ Data)
```

Rules:

- `Core` references nothing except the BCL. It never reads the system clock (`DateTime.Now`), never uses `System.Random`, and never touches files.
- The UI talks to `Core` through a `GameSession` facade:
  - **commands** (`AdvanceDay`, `MakeBid`, `HireStaff`, `StartStadiumProject`, …) return a result plus generated inbox items
  - **queries** return read-only views
- Long work (advancing a week, simulating a season, saving) runs on a background thread. The UI receives progress through `IProgress<T>`, and commands are serialised through a single-writer queue, so the UI never blocks.
- `Data` maps the World to and from SQLite. `Core` defines the `ISaveStore` interface it needs.

## Game calendar

- `GameDate` is a day number with a calendar facade (year, month, day, weekday). Seasons are labelled by start year (2026/27 = `2026`).
- **Daily pipeline** (fixed order, deterministic):

  ```
  1. Scheduled jobs due today (ledger-guarded)
       season rollover · contract expiry · retirement · youth intake
       wage run (1st of month) · monthly commercial income · board monthly review
       transfer window open/close
  2. Construction progress (stand projects tick; completion → capacity change)
  3. Medical: injury recovery tick; suspensions do not tick by day (served per match)
  4. Training & development (non-matchdays): fitness, morale, attribute growth/decline
  5. Transfers & contracts: negotiations resolve; AI clubs act (deterministic order by ClubId)
  6. Matches scheduled today: team selection (AI/delegate/player) → engine → apply events
  7. Post-match: tables, discipline (bans), finances (gate), morale, reputation
  8. Weekly (Sunday): board confidence update; AI manager hiring for vacancies
  9. Inbox generation & "needs attention" evaluation (stops Continue)
  ```

- The same pipeline runs in the desktop game and in the headless runner.

## Competition rules

These are covered in [[League Format and Board Oversight|League-Format-and-Board-Oversight]]. In code, `CompetitionRules` is an immutable record loaded from the starting database. `Pyramid` holds the ordered tiers and the movement rules between them. The rules are validated at load time.

## Match events

The engine works on a minute-level possession model:

1. Every simulated "phase" picks the team in possession. The chance depends on midfield strength, tempo and pressing.
2. The team in possession tries to progress the ball.
3. A shot happens with a probability that depends on attack vs. defence quality, tactics and fatigue.
4. Shot quality (xG) is drawn, and then the finish is resolved.

Fouls, cards and injuries are drawn from tackle volume (pressing raises it), aggression and fatigue.

```csharp
record MatchEvent(int Minute, int Second, MatchEventKind Kind, ClubId Team, PersonId? Player,
                  PersonId? Other, double Xg, string? Detail);
// Kinds: KickOff, Possession, Chance, Shot, ShotSaved, ShotWide, Goal, Foul, YellowCard,
//        SecondYellow, RedCard, Injury, Substitution, TacticChange, HalfTime, FullTime
```

- `MatchResult` = the event list plus a final score. **Everything else is derived** from that same list:
  - `MatchStats.From(events)`
  - `Commentary.Render(events)`
  - `Ratings.From(events)`
  - `Discipline.Apply(events)` (bans)
  - `Medical.Apply(events)` (injuries)
- **Live mode**: the engine runs as an `IEnumerator<MatchEvent>`. The UI pulls events at the chosen speed. A substitution or tactic change is a command fed back into the engine at the current minute.
- **Instant mode**: the same engine with no pauses.
- **Light detail** (background leagues at scale): `QuickResultModel` draws Poisson goals from team strengths and generates only Goal/Card/Injury events, so the derived systems still work.

Tactics in M1:

- **Formation**: 4-4-2, 4-3-3, 4-2-3-1, 3-5-2, 5-3-2
- **Roles**: GK, CB, FB, DM, CM, AM, W, ST (one per slot)
- **Pressing**: Low / Medium / High
- **Tempo**: Slow / Normal / Fast
- **Defensive line**: Deep / Normal / High

Effects:

| Setting | Gain | Cost |
|---|---|---|
| High pressing | More turnovers and chances | Faster fatigue, more fouls |
| Fast tempo | More shots | Lower accuracy, more turnovers |
| High line | Compresses the space the opponent plays in | Exposes the defence to through balls when defenders lack pace |

## Persistence: how simulation state is saved

- **Hot state in memory**: the `World` aggregate. Entities sit in ID-indexed lists.
- **Save** writes the whole hot state, plus any cold data not yet persisted, to a **new SQLite file** in one transaction:
  1. Write `slot.db.tmp` (journal mode `OFF` + single transaction, so it is fast; `synchronous=FULL`, so the commit returns once the file is on disk).
  2. `PRAGMA integrity_check`, then load the world back from the file and compare its world hash with the one in memory. Both run on the connection that wrote the file: reopening a just-written file costs hundreds of milliseconds on Windows.
  3. `File.Replace(tmp, slot.db, slot.db.bak)`. This is an atomic rename on NTFS, and it keeps the previous copy.
- **Interrupted save** (power loss or crash at any step):
  - the old `slot.db` is intact, or `slot.db.bak` exists
  - on startup, a stray `*.tmp` is deleted, and a missing or unreadable `slot.db` with a readable `.bak` is restored (an unreadable file is kept as `.damaged`)
  - the save list marks recovered slots
- **Autosave**: rotating slots `autosave-1..3`, written at configurable intervals (default weekly and before every match the player watches). The UI stays responsive because saving happens on a background thread, using a **snapshot copy** of the hot state taken between days.
- **Load**: read the hot tables into the `World`. Cold tables stay on disk and are queried lazily by history screens.
- **Scale path (M3+)**: dirty-tracking per entity. A save copies the previous slot with the SQLite backup API and then applies deltas. Cold history (old match events) moves to append-only tables written once.

### Careers

`%LOCALAPPDATA%\Clubhouse\careers\<careerId>\`:

- `career.json`: name, created date, game version, world seed, starting database ID and hash
- `saves\manual-<name>.db`, `saves\autosave-<n>.db`
- `logs\`: the command journal (see *Bug reproduction*)

### Operation ledger (idempotency)

- Every batch operation that changes money or world structure runs through `OperationLedger.Run(key, action)`.
- Example keys: `wage-run:2027-03`, `rollover:2026`, `fixtures:2027:comp-2`, `contract-expiry:2027`, `transfer:<transferId>`, `promote:2026:club-14`.
- The ledger is part of the world state and is saved with it. A key that is already present is a **no-op**.
- Rollover is a sequence of **steps**, each with its own key. The world is saved after rollover.

| Interruption point | Result after load and resume |
|---|---|
| Before a save | The day replays from the last save: same seed, same result |
| After a save | Ledger keys stop double application |

- Transfers are one atomic in-memory operation: fee moved, contract created, registration moved. All of it is applied or none of it is, and it is ledgered by `transferId`.
- Tests assert that running the rollover twice, or rolling over, saving, loading and rolling over again, gives identical worlds with no duplicate payments, fixtures or movements.

### Bug reproduction

- **Determinism**: the same (game version, save file, command journal) always gives the same world. There are no hidden inputs.
- **Command journal**: every player command, with its game date and parameters, is appended to `logs\commands-<saveId>.jsonl`.
- **Report bundle**: `Help → Report a problem` zips the most recent save, the command journal since that save, `career.json`, the game version and the build hash.
- **Replay**: `clubhouse-headless replay --save x.db --journal y.jsonl --until 2027-11-03` re-executes and prints a per-day world hash. Developers bisect to the first diverging day.
- The **world hash** (xxHash of a canonical serialisation of hot state) is computed on demand, and in debug builds every day.
- The game version and the save schema version are both in `save_meta`. Replays refuse to run on a different game build unless forced.

### Save compatibility

- `PRAGMA user_version` = save schema version. `Clubhouse.Data/Migrations/` holds ordered, forward-only SQL migrations `N → N+1`.
- Loading an older save: copy it to tmp, migrate, verify, then load. The original file is never altered.
- Loading a newer save: refused, with a message.
- Golden-save tests: saves from each released schema version are stored in `tests/golden/`. CI loads and migrates every one of them.

### Data validation (custom databases and imports, later)

- The **starting database** (fictional nations, clubs and people) is a separate, read-only SQLite file or generator output, identified by `(dbId, version, hash)`. A career *copies* it into its first save. **Active careers never write to the starting database.**
- Importers validate before use:
  - schema version
  - referential integrity (contracts point to existing people and clubs)
  - value ranges (attributes 1–20, dates, wages ≥ 0)
  - unique IDs
  - pyramid consistency (movement slots balance)
  - each division's club count matches its rules
  - each club meets a minimum squad size

  The validator returns a list of errors and warnings, and the import is rejected on any error.
- Text fields are length-limited and treated as display data only.

## Database model (save schema v1)

All IDs are `INTEGER` and stable. They are never reused within a world.

```
save_meta(key TEXT PK, value TEXT)                -- schema_version, game_version, world_seed,
                                                  -- current_date, world_hash, career_id, start_db
operation_ledger(key TEXT PK, game_date INT)

nation(id PK, name, reputation)
competition(id PK, nation_id FK, name, tier, kind, rules_json, detail_level)
season(id PK, competition_id FK, year, status)            -- status: scheduled/active/finished
season_entry(season_id FK, club_id FK, final_pos, P, W, D, L, GF, GA, pts, PRIMARY KEY(season_id, club_id))
fixture(id PK, season_id FK, round, date, home_id FK, away_id FK,
        home_goals NULL, away_goals NULL, attendance NULL, status)
-- S2: match events are a binary column fixture.events (sheets, events, final fitness), not rows; see Slice S2
match_event(fixture_id FK, seq, minute, second, kind, club_id, person_id NULL,
            other_id NULL, xg, detail, PRIMARY KEY(fixture_id, seq))   -- cold after season ends

club(id PK, name, short_name, nation_id, reputation, balance, wage_budget, transfer_budget,
     manager_id NULL FK person, board_json)
stadium(club_id PK FK, name)
stand(id PK, club_id FK, side, capacity, condition, status, closed_seats)
facility_project(id PK, club_id FK, stand_id FK, kind, cost, start_date, end_date,
                 added_capacity, status)

person(id PK, kind, first_name, last_name, birth_date, nation_id, reputation)
player_attr(person_id PK FK, position, ca, pa, fitness, morale, form,
            finishing, passing, tackling, pace, stamina, positioning, goalkeeping, aggression,
            injury_until NULL, ban_matches, yellow_count)
staff_attr(person_id PK FK, role, coaching, judging_ability, medical, tactical, commercial,
           youth, management)
contract(id PK, person_id FK, club_id FK, kind, role, start_date, end_date, weekly_wage,
         status)                                   -- active/expired/terminated
transfer(id PK, person_id FK, from_club FK NULL, to_club FK, date, fee, kind)  -- kind: permanent/loan/free
loan(id PK, transfer_id FK, end_date, wage_share)

-- S2: stored as finance_chunk(first_ord PK, year, count, data BLOB), one binary chunk per calendar year; see Slice S2
finance_txn(id PK, club_id FK, date, category, amount, op_key NULL)
                                                  -- op_key links to ledger; UNIQUE(club_id, op_key, category)

manager_career(id PK, person_id FK, club_id FK, start_date, end_date NULL, end_reason,
               played, won, drawn, lost, honours_json)
board_objective(id PK, club_id FK, season_year, kind, target, importance, status)
board_state(club_id PK, confidence, results, finances, objectives, ultimatum_until NULL,
            warnings)
honour(id PK, season_id FK, club_id FK, kind)     -- champion, promoted, relegated
delegation(club_id FK, department, mode, approval_limit, PRIMARY KEY(club_id, department))
inbox_item(id PK, date, category, title, body, needs_action, resolved)
scout_report(id PK, scout_id FK, player_id FK, date, est_ca, est_pa, confidence)
```

Indexes cover `fixture(season_id, date)`, `contract(club_id, status)`, `contract(person_id)`, `finance_chunk(year)` and `transfer(player_id)`.

The tables as built in schema v1 are in `src/Clubhouse.Data/SaveSchema.cs`; [[Slice S2|Slice-S2-Persistence]] lists where they differ from this model and why.

## Performance targets

**Reference machine**: a 4-core / 8-thread laptop CPU from around 2019 (Core i5-8265U class, about 50% of the single-thread speed of a Ryzen 7 5700X), 8 GB RAM, SATA SSD, Windows 11. The development machine (Ryzen 7 5700X, 64 GB, NVMe) runs the benchmarks and applies a ×2.5 safety factor.

| Metric | Target on the reference machine (M1 world: 68 clubs, ~2.3k people) | Large-world target (M5: 40 nations, 3k clubs, 300k people, 6 full nations) |
|---|---|---|
| One full-detail match (instant) | ≤ 5 ms | ≤ 5 ms |
| Advance one non-match day | ≤ 30 ms | ≤ 300 ms |
| Advance one week (with a full round) | ≤ 300 ms | ≤ 3 s |
| Simulate a full season headless | ≤ 10 s | ≤ 3 min |
| Save | ≤ 1 s | ≤ 5 s (incremental) |
| Load | ≤ 1 s | ≤ 8 s |
| Save size, new career | ≤ 10 MB | ≤ 400 MB |
| Save growth per season | ≤ 6 MB | ≤ 60 MB (events archived and compacted) |
| Memory (working set) | ≤ 400 MB | ≤ 2.5 GB |
| UI frame during a long operation | UI thread never blocked > 50 ms | same |

The headless `benchmark` command reports each metric. CI fails if a metric regresses by more than 20% against the stored baseline.
