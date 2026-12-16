# Slice S3c: Match Centre and Background Saving

S3c is the last part of S3. It puts your matches on screen, live, and takes saving off the game's critical path. S3 was split in three, each its own pull request:

| Part | Contents |
|---|---|
| [[S3a|Slice-S3a-Desktop-Shell]] | The app, start screen, shell, inbox, squad, tables, fixtures, saves |
| [[S3b|Slice-S3b-Club-Screens]] | Tactics and line-up, staff and delegation, scouting, transfers, loans, finances, stadium, board, career and jobs |
| **S3c (this page)** | Live match with substitutions and tactic changes; saving from a snapshot in the background |

**Status:** in review.

## What the player sees

- **Continue stops at kick-off** on your match days. The match centre opens with both teams. Your line-up and tactic can still be changed first.
- **Kick off** plays the match minute by minute: commentary (newest first), the score and clock, statistics (possession, shots, on target, expected goals, fouls, cards), and your players with their fitness. Choose Slow, Normal or Fast, pause, or skip to full-time. The match waits while you look at another page.
- **Substitutions and tactic changes** apply from the next minute. The assistant still replaces tired players from the 58th minute, as before.
- **Instant result** plays the match without watching it.
- Between matches the page shows your last match: score, commentary and statistics, and when the next one is.
- With a match waiting, Continue first opens the match centre. Pressed again there, it takes the result and carries on.

![Kick-off](images/s3c/match-ready.png)
![Live](images/s3c/match-live.png)
![Full-time](images/s3c/match-full-time.png)

The screenshots come from the headless view tests (`Clubhouse.Desktop.Tests`), which also fail on any binding warning.

## How it works

### The day is split at kick-off

`GameSimulator.AdvanceDay` is now `BeginDay` followed by `FinishDay`:

| Half | Runs |
|---|---|
| `BeginDay` | The date moves on; scheduled jobs, recovery and training, the market, building work, the jobs market and the delegates |
| `FinishDay` | Every match of the day, then the weekly board review and staff reminders |

Between the two, `World.MatchesPending` is set. It is part of the world hash and of the save (`matches_pending` in `save_meta`; older saves without the key load as finished days), so a game saved at kick-off loads with its match waiting. Any command that moves time while a match is waiting (Continue, `advance`) plays the day's matches first.

### Commands

| Command | JSON | Does |
|---|---|---|
| `ContinueCommand(MaxDays, StopForMatches)` | `continue` (`stopForMatches` is written only when true) | With `StopForMatches`, stops after `BeginDay` on the player's match days. The desktop app always sets it; the headless runner does not |
| `PlayMatch(Orders)` | `play-match` | Plays the waiting day: the player's match with their orders, the other matches as usual, then the rest of the day. Fails when nothing is waiting |

### A watched match is the match the game plays

The match engine now runs in steps. Step 0 is the kick-off; each later step is one minute, added time included. `MatchEngine.Tick` counts the steps played. An order (`MatchOrder`: a substitution, or a tactic) is scheduled at a step and applied at the start of that step, before the minute is simulated. A substitution that is no longer possible when its step comes (the player was sent off, no windows left) is skipped, the same way live and in a replay.

`LiveMatch` is what the match centre steps through. It builds the engine for the player's fixture exactly as `FinishDay` will: the same teams, the same tactic and the same random stream (`Rng.For(seed, "match", fixtureId)`). It never writes to the world: team selection is split into `Delegates.ChooseTeam`, which only reads, and `PickTeam`, which also writes the delegates' log and any inbox note. Each change you make is recorded as a `MatchOrder` at the step it takes effect.

At the final whistle the match centre sends one `play-match` with those orders. `FinishDay` schedules them on a fresh engine, which plays the identical match: the stored events equal what you watched, event for event. That command is what goes into the journal, so a replay plays the same match too.

While a match is live the shell runs no other command (`ShellViewModel.IsMatchLive`): Continue, Save, Main menu and the other pages' buttons are disabled, and `Execute` refuses anything but `play-match`. You can still move between pages to look.

### Saving from a snapshot

S2 saved on the worker thread: build the rows, commit, run the integrity check, load the file back to compare its hash, swap it in. The game waited for all of it. Now a save has two halves:

| Half | Where | Steps |
|---|---|---|
| `SaveFile.Snapshot` | The worker, while nothing changes the world | Hash the world, write every row into an in-memory SQLite database |
| `SaveFile.Commit` | A background thread, while play goes on | Copy the in-memory database to `*.tmp` (SQLite's backup API), integrity check, load it back and compare with the snapshot's hash, swap it in |

`SaveFile.Write` is still the two together. `SavedGame.BeginSave` and `BeginAutosave` take the snapshot and return a task that completes when the file is on disk. Background writes run one at a time, in order.

**Journals.** Until the new save is safely on disk, each command goes into two journals: the old save's and the new save's. When the write succeeds, the new journal becomes the current one and the old one is closed. If it fails, the new journal is deleted, and the old save with its journal still reproduces the game. A failed autosave is reported in the status bar.

**Recovery.** `CareerStore` keeps the slots being written. Recovery does not delete their `*.tmp` files or restore their backups, and the next autosave picks a different slot.

**Autosaves** are still weekly, and now also at kick-off of each of your matches, so you can go back to the start of a match.

## Tests

`MatchCentreTests` (core, persistence and the screen):

| Test | Checks |
|---|---|
| Steps equal instant | Stepping the engine gives the same events as playing it at once |
| Scheduled orders replay live ones | A substitution and a tactic change given live at step 30 play the same when scheduled at step 30 |
| Impossible orders are skipped | A scheduled substitution for someone not playing, or with a player not in the squad, does nothing |
| Live match is the played match | Continue stops at kick-off; watching changes nothing (world hash); `play-match` stores the same events; the journal, through its JSON, replays to the same world |
| Waiting match is played by the next command | `advance`, a plain Continue and reaching a date each play it first; `play-match` with nothing waiting fails |
| Choose team is read-only | Choosing writes nothing; picking plays the same eleven and logs it |
| Saved before kick-off | A save at kick-off loads with the match waiting; both worlds play on to the same hash |
| Autosave at kick-off | Asked for once at kick-off |
| Snapshot is a copy | Play on after a snapshot; the file loads to the snapshot |
| Background save and two journals | Play goes on during the write; the start save with the old journal and the new save with its journal both replay to the final world |
| Slot being written is left alone | Recovery keeps its temporary file; the next autosave picks another slot |
| Failed background save | Its journal is deleted; failures are reported; the old save and journal still replay |
| Match centre live | Kick off, the lock, pause, a substitution, a refused and an accepted tactic change, speed, skip to full-time; the journal holds `play-match` with both orders and replays to the same world |
| Match centre instant | Instant result; Continue on the match centre plays on; a background save from the shell, a name too long, failed saves in the status bar |
| Out of work | The page says so |

`SessionTests.AllCommands` has `play-match` (with and without orders) and a stopping Continue. The view tests play a live match in the real window and take the three screenshots above.

**Results:** 180 core tests and 5 view tests pass. Coverage 96.8% lines, 86.4% branches (minimums 90/85).

## Benchmark

20 seasons, seed 1, development machine: plausibility PASS, save size PASS.

| Measure | Result |
|---|---|
| Mid-season save, in all | avg 535 ms, max 1,195 ms |
| Of which the game waits for (the snapshot) | avg 229 ms, max 325 ms |
| Load | avg 150 ms |
| Match day | avg 3.0 ms, p95 8.6 ms |
| Match engine | 0.28 ms a match |

A typical late save: snapshot 284 ms (all rows; the in-memory commit is free), then in the background: write 65 ms, integrity check 35 ms, read-back check 189 ms, swap 5 ms. The slowest write (748 ms) was the disk, which the game no longer waits for.

## Left for later

- Turning off the assistant's substitutions during a watched match.
- Changing the formation mid-match does not move players to new positions yet (as before S3c).
- Player ratings, a match report page, and highlights instead of every minute.
- Watching other matches of the day, and live scores from them.
- The snapshot still writes every row: M3's incremental saves (only what changed) will shorten it.
