# Assumptions and Decisions

Working title: **Clubhouse**, an original, illustrated, single-player football club management and tycoon game for Windows.

This file records the assumptions behind the design and lists which decisions are cheap or expensive to reverse. When a decision changes, update this file in the same commit.

## Football rules assumptions

| Area | Assumption (default) | Configurable? |
|---|---|---|
| Points | Win 3, draw 1, loss 0 | Yes, per competition |
| Tie-breakers | Points, goal difference, goals scored, head-to-head points, head-to-head away goals, then a deterministic drawing of lots (seeded) | Yes, ordered list per competition |
| Match length | 90 minutes plus simulated stoppage time. League games have no extra time or penalties | Cup rules arrive later |
| Squad registration | Unlimited first-team squad in M1. Match-day squad of 11 starters and 7 substitutes. Up to 5 substitutions in 3 windows (half-time does not count as a window) | Yes |
| Cards | Two yellows make a red. A straight red is a 1-match ban (3 for violent conduct). 5 league yellows give a 1-match ban; the yellow count resets at season end | Yes |
| Bans | Served in the same competition's fixtures in date order | Yes |
| Transfer windows | Summer (season start to day 62) and winter (a 31-day window in mid-season). Free agents can sign at any time | Yes |
| Season | About 46 rounds for 24-club divisions. Starts early August and ends in early May | Yes |
| Contracts | End on 30 June of the final season. Players over 24 leave freely when their contract ends; no compensation model in M1 | — |
| Promotion / relegation | Fixed slots per division boundary (see [[League Format and Board Oversight|League-Format-and-Board-Oversight]]). Play-offs come later | Yes |

## User experience assumptions

- The player is the **manager / director of football hybrid**. They run the club within a budget set by the board, but they do not own it.
- **Illustrated, not text-based** (owner's decision, December 2026; this replaces the original "text-first" assumption). The ground, campuses, estate and calendar are drawn from the simulation's data, alongside clear tables and reports. Matches are still shown as live text commentary and statistics; a drawn match view is not planned yet.
- **Football and club-building weigh the same** (owner's decision, December 2026). Infrastructure, the estate, and heritage and culture matter as much as the football.
- **Windows only. Fictional data only** for now (owner's decisions, December 2026). See [PROJECT_VISION.md](https://github.com/giddy-elysium/build-me-a-team/blob/main/PROJECT_VISION.md) for the full list.
- **Keyboard- and mouse-friendly** desktop layout:
  - left navigation rail, central content, right context panel
  - a single **Continue** button advances time and stops on anything that needs a decision
- **Delegation is a first-class mode**, not a fallback. Every department has a delegate, an approval limit and an "ask me / tell me / don't tell me" setting.
- Time only moves when the player presses Continue. There is no real-time clock outside matches.
- The UI uses English only at first. All strings go through a resource layer so the game can be localised later.

## Technology decisions

| Decision | Choice | Reversal cost |
|---|---|---|
| Language/runtime of simulation core | **C# on .NET 10 LTS**, x64 | **High.** It is the whole game |
| Live state vs storage | **In-memory domain model** for hot state. **SQLite** stores saves and cold history | **High.** Changes every system's access pattern |
| ID scheme | **Typed 32-bit integer IDs per entity kind**, never reused within a world. Starting-database entities keep their source IDs | **High.** Saves, logs, mods and imports all depend on it |
| Determinism contract | Own PRNG (xoshiro256\*\*), separate streams per subsystem with seeds derived from (world seed, date, purpose, entity), ordered collections only, and no wall-clock or thread-timing input | **High.** Bug reproduction depends on it |
| Calendar granularity | **One-day tick**. Matches are simulated minute by minute inside a day | **High** |
| Idempotent scheduled operations | Every money or world-changing batch job is keyed by `(operation kind, date, scope)` and recorded in a ledger | **High.** Required for safe rollover |
| Save format | One SQLite file per save slot, written to `*.tmp` and swapped in atomically, with schema versioned in `PRAGMA user_version` | **Medium** |
| Desktop UI framework | **Avalonia 12** (11 when planned; 12 was current when S3 started), MVVM with CommunityToolkit.Mvvm. ViewModels live in their own library with no UI-framework types | **Low–Medium.** Only views would change |
| Data access | `Microsoft.Data.Sqlite` with hand-written SQL, no ORM | **Low** |
| Tests | xUnit. Acceptance tests run against the headless core | **Low** |

### Alternatives considered

- **WPF**: equally capable on Windows, but Windows-only and harder to drive in headless UI tests. Avalonia's XAML/MVVM model is close enough that we could switch back.
- **SQLite as live state** (query on demand during simulation): simpler to persist, but 10–100× slower in the match and AI loops, and it makes determinism depend on query plans. Rejected.
- **Rust + Tauri**: faster in raw terms, but needs two languages and slows iteration on game rules.
- **Electron**: high memory baseline, which conflicts with the memory targets.
- **Game engines**: no benefit for a UI made of tables and text.

## Scale assumption (important)

The first release ships one nation with three divisions, but the game must grow to a **modern-scale world**: dozens of nations, thousands of clubs, and 300k+ people (players and staff) with detailed attributes and history. These rules apply from day one:

1. **Tiered simulation detail.** Each competition runs at a *detail level*:
   - **Full**: full match engine and full AI.
   - **Light**: a fast statistical result model, simplified AI and aggregated stats.
   - **Dormant**: people age and contracts expire; no fixtures.

   The player chooses which nations run at Full when starting a career, as in the genre's classics.
2. **Hot/cold split.**
   - Hot (in RAM): current people, contracts, clubs, current-season fixtures and tables.
   - Cold (in SQLite): finished seasons, match events older than the current season, career history, transfer history.

   The UI reads cold data through query services.
3. **Compact storage.** Attributes are stored as `byte` (1–20). Collections are indexed by ID in arrays, not dictionaries, on hot paths.
4. **Incremental saves (M3+).** Entities carry a dirty flag, so a save writes only changed rows into a copy of the previous slot. M1 writes full snapshots because they are small at three-division scale.
5. **Virtualised UI grids everywhere.** Player search has to cope with 300k rows.
6. **Benchmarks include a large-world scenario** (see [[Architecture and Database|Architecture-and-Database]]), so a regression appears early.

## Decisions made in S1b

| Decision | Choice | Why |
|---|---|---|
| Wage pricing | Market wage is priced against the **division's measured level** (average best-XI ability, measured each pre-season), not a fixed level per tier | Wages grow with the cube of ability, so a fixed level turned ability drift into runaway wage inflation |
| Wage budget | Covers players, key staff and the manager | One budget for the board to judge and the player to spend |
| Inherited overspend | The board judges wage spend against the larger of the budget and the wage bill at appointment | "Honest board": a new manager isn't sacked for a predecessor's contracts |
| Mathematical failure | A position objective fails only when at least N other clubs already have more points than the club's maximum | No premature rule-2 dismissals |
| Candidate scoring | Reputation fit peaks at the club's level; AI managers don't step far down; no re-hire by a board within two years of sacking | Keeps the jobs market believable and gives the player a chance |
| Delegated selection | AI clubs and the player's assistant use the same selection code; the assistant's quality sets how much fitness counts | Delegation quality matters, and there is only one place to tune it |
| Player's inbox only | Inbox items and department logs exist only for the player's club; AI clubs run the same rules silently | Keeps memory flat at large-world scale |

## Decisions made in S2

| Decision | Choice | Why |
|---|---|---|
| Save contents | A save is a full copy of `World`. Random numbers are derived from the seed and a purpose, so there is no generator state to save | One place holds all state; nothing hidden can be lost |
| History as binary chunks | Match events (one value per fixture) and the finance ledger (one value per calendar year) are compact binary columns, each starting with a format version | As rows they were 80% of a 20-season save and most of its write time; the game always reads them whole |
| Verification | Every save is loaded back from the new file and its world hash compared before the swap. The hash covers every saved value | A mapping mistake can't silently corrupt a career |
| Player commands | Everything the player does is a `GameCommand` run by `GameSession` and recorded in a JSON-lines journal per save. Command names are part of the format | Same save + same journal = same world, so bug reports are reproducible |
| Journal per save | Saving starts a new journal; loading a save again starts its journal afresh | The journal always describes the latest play from that save |
| Schema changes before release | Save schema v1 can still change in place until the first release; after it, every change needs a version and a migration | No released saves exist yet |

## Decisions made for the game screen

| Decision | Choice | Why |
|---|---|---|
| Shell layout | **The mix**: A's grouped sidebar and Home dashboard, B's sub-tabs and detail panel, C's week strip and a Continue that says what it will stop for ([[options|Game-Screen-Design]]) | Scales to every planned screen, keeps time visible, and keeps every page within three clicks |
| Order of work | Layout, then a design system, then the S3a shell rebuilt to it, then S3b screens | S3b adds about a dozen screens; each should slot into a frame that already exists |
| "Needs you" colour | Amber is reserved for things waiting on the player | One signal the player learns once |
| Navigation | Map 1 groups (Today, Team, Club, Competition, You), with Scouting, Transfers and Loans together under Club | Literal labels; the market pages are used together |
| Icons | Line for navigation, Bold line at small sizes, Tile for inbox categories | Calm data screens, legible small, fast inbox scanning |
| Colour | A colour per area on icon tiles and page headers; the top bar in the club's kit colours (kit colours to be added to the world) | Areas are recognisable at a glance; your club feels like yours |

## Flagged before implementing

These are the expensive-to-reverse decisions above: language, in-memory/SQLite split, ID scheme, determinism contract, daily tick, and operation ledger. They are adopted for slice 1. Any change after M1 needs a save-migration plan.
