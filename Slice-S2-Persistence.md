# Slice S2: Persistence

S2 makes a career survive closing the game. It adds SQLite saves, autosaves, crash recovery, several careers side by side, and a log of the player's commands that can be replayed to reproduce a bug. It builds on S1, S1b and S1c. The acceptance criteria are AC-24 to AC-27 in [[Milestones and Acceptance Criteria|Milestones-and-Acceptance-Criteria]], and AC-03's "rollover → save → load → rollover" case.

**Status:** done on branch `feature/s2-persistence`, in review.

## Scope

| In S2 | Later |
|---|---|
| `Clubhouse.Data`: save schema v1 in SQLite, written with `Microsoft.Data.Sqlite` and hand-written SQL | Incremental saves with dirty tracking (M3) |
| A save holds the whole world: every club, person, contract, fixture, match, transaction, inbox item and ledger key | Cold history tables queried lazily by history screens (M3) |
| Atomic write: `*.tmp`, integrity check, read back and compare the world hash, then swap with a `.bak` copy | Golden saves in `tests/golden/`, from the first released schema version |
| Recovery on start: stray `*.tmp` deleted, a missing save restored from its `.bak`, recovered slots marked | Migrations `N → N+1` (the folder exists; v1 has none) |
| Newer schema version refused with a message, and the file left untouched | Report-a-problem bundle (zip) — needs the desktop app (S3) |
| Careers: a folder per career with `career.json`, manual saves and three rotating autosaves | Save thumbnails, save descriptions written by the player |
| `GameSession`: every player command goes through one place, which runs it and appends it to the command journal | Background-thread saving with a snapshot copy (S3, with the UI) |
| Command journal (`.jsonl`) per save, and replay: load a save, re-run the journal, print a world hash per day | |
| A world hash that covers everything a save holds | |
| Headless `save`, `load` and `replay` commands; `benchmark` reports save and load time and save size | |

## Design

### What is saved, and how

Every piece of state lives in the `World` object (S1–S1c kept it that way), so a save is a full copy of `World`. Random numbers come from streams derived from the seed and a purpose, never from stored generator state, so there is no RNG state to save.

Schema v1 follows the [[database model|Architecture-and-Database]] with these changes, found while mapping the real classes:

| Change | Why |
|---|---|
| **Match events are one compact binary column per fixture** (`fixture.events`), not a row per event | About 1,500 matches a season × ~150 events would be ~220k rows a season, too slow and too big for the ≤6 MB/season growth target. Nothing in the game reads events by query; the whole match is always read together. The blob starts with a format version byte |
| Competition rules and division economics are JSON columns on `competition` | They are small, read-only records that change with the rules, not the schema |
| Board objectives, recent points, inbox, department log, offers, applications, news and season tables get their own tables | So history screens can query them later without loading the world |
| **The finance ledger is one binary chunk per calendar year** (`finance_chunk`), not a row per transaction | After 20 seasons the ledger is 131k transactions: 80% of the save's rows and most of its write time. Finance screens read a year and filter it, which one decoded chunk does in under a millisecond |
| Players, managers and staff share the `person` table, with `player`, `manager` and `staff` tables for the kind-specific columns | IDs are shared across kinds already |

Dates are stored as day numbers. Doubles are stored as SQLite `REAL`, which is the same 64-bit value, so a load gives back exactly what was saved.

### Writing a save safely

1. Write `slot.db.tmp` in one transaction, with the journal off (fast; the file is thrown away if anything fails) and `synchronous=FULL`, so the commit returns only once the file is on disk.
2. Run `PRAGMA integrity_check`, then load the world back from the file and compare its world hash with the one in memory. Both happen on the connection that wrote the file (see *Problems found*).
3. `File.Replace(tmp, slot.db, slot.db.bak)`: an atomic swap that keeps the previous save as `.bak`. The first save of a slot is a plain move.

If the game stops at any point, either the old `slot.db` is intact or `slot.db.bak` is. On opening a career, stray `*.tmp` files are deleted, and a missing or unreadable `slot.db` is restored from a readable `.bak` (an unreadable file is kept as `.damaged`). The save list marks a restored slot as recovered until the slot is saved again.

### Careers on disk

```
<root>\careers\<careerId>\
  career.json                 name, created, game version, world seed, manager, club
  saves\manual-<name>.db
  saves\autosave-1.db … autosave-3.db
  logs\commands-<saveId>.jsonl
```

`<root>` is `%LOCALAPPDATA%\Clubhouse` in the game; tests and the headless runner pass their own. Autosave writes to the oldest of the three slots, every Monday and on request (S3 will add "before a match you watch").

### Command journal and replay

`GameSession` is the only way a player changes the world: start a career, Continue, apply for a job, answer a decision, set delegation, pick the team, bid, list, loan, hire, dismiss and expand a stand. Each command is a record. The session runs it and appends `{date, command}` as one JSON line to the journal of the save the career was last loaded from or saved to.

Replay loads a save, runs the journal's commands in order, and prints the world hash after each day. Because commands include Continue, time advances exactly as it did for the player. The same save and journal always give the same hashes (AC-26), so the first day whose hash differs points at the bug.

### Schema version

`PRAGMA user_version` holds the save schema version (1), and `save_meta` repeats it with the game version. A save with a newer version is refused before anything is written: the file is opened read-only.

## Acceptance tests

| Criterion | Test |
|---|---|
| AC-24 round trip | Save and load give the same world hash, a field-by-field comparison of the two worlds finds no difference, and both worlds then simulate the same next 60 days |
| AC-25 recovery | An interrupted save (a stray or truncated `.tmp`, or a missing save with a `.bak`) leaves the previous save loadable, removes the `.tmp`, and the save list shows the recovery |
| AC-26 determinism | The same save and journal, replayed twice, give the same hash every day, and the same hashes as the original play |
| AC-27 schema version | A save with `user_version` 2 is refused with a clear message, and its bytes are unchanged |
| AC-03 (save case) | Rollover → save → load → rollover gives the same world as one rollover, with no double payment, fixture set or movement |

## Results

### Tests

**130 of 130 pass** (72 from S1–S1c, 58 new). Coverage: 97.8% of lines and 90.7% of branches; `Clubhouse.Data` on its own 96.8% and 91.6%.

| Group | Tests |
|---|---|
| AC-24 | A mid-season world with a career, transfers, loans, a stand under construction, inbox decisions, a chosen line-up and a custom tactic: same hash after load, a field-by-field comparison of every object finds no difference, and both worlds simulate the same next 60 days. A new world round-trips too |
| AC-25 | Interrupted swap (`.tmp` left, save missing): previous save restored, `.tmp` removed, the list shows the recovery until the next save. A truncated `.tmp`. A damaged save restored from `.bak` and kept as `.damaged`. A failure just before the swap leaves the old save byte for byte |
| AC-26 | A career played through the session from its first save, replayed twice: every daily hash matches both times and matches the original play. With autosaves on: three rotating slots, and the last autosave plus its journal reproduces the final world. A journal from another save is refused |
| AC-27 | `user_version` 2 is refused with "made by a newer version", and the file's SHA-256 is unchanged. Non-saves and missing files are refused |
| AC-03 (save case) | Rollover → save → load → rollover: same hash, no extra transactions or fixtures |
| Session and journal | All 16 commands round-trip through JSON and run through the session (failures are recorded too); the weekly autosave trigger; commands that need a club fail cleanly |
| Careers | Two careers side by side with their own saves; autosave rotation by age; names can't escape the career folder |

CI also plays a one-season career on disk, replays its journal from the first save, and fails unless it ends on the same world hash.

### Benchmark

`benchmark --seasons 20 --seed 1`: **Plausibility PASS, Save size PASS.** The simulation figures are unchanged from S1c (non-match day avg 0.78 ms, match day 2.30 ms, season 0.36 s, peak working set 144 MB).

| Save metric | Result | Target |
|---|---|---|
| New career | 0.69 MB | ≤ 10 MB |
| Mid-season, first season | 4.62 MB | |
| Mid-season, after 20 seasons | 9.90 MB | |
| Growth | 0.28 MB a season | ≤ 6 MB a season |
| Load | 80–130 ms | ≤ 1 s on the reference machine (≤ 0.4 s here) |
| Save, early seasons | 200–300 ms | ≤ 1 s on the reference machine (≤ 0.4 s here) |
| Save, mid-season after 20 seasons | 0.3–0.9 s, spikes to 2 s | ≤ 1 s on the reference machine (≤ 0.4 s here): **over** |

Save times on the development machine vary by 3× between identical runs (other processes and the virus scanner share the disk). The benchmark prints each save's steps. A typical late save: rows 300 ms, commit 170 ms, integrity check 25 ms, read-back check 165 ms.

### Problems found and fixed during verification

- **Saving took 1.3–2.3 s even for a new world.** Reopening the just-written file to verify it took 250 ms (a plain load takes 40 ms), and opening it again to flush it took 200–600 ms: Windows rescans a file each time it is opened after a write. Writing, checking, verifying and flushing now happen on one connection.
- **Commits were 20× slower than they should be.** SQLite's default 2 MB page cache spilled pages to disk during the insert. A 128 MB cache limit (used only as needed) lets the commit write the file in one pass.
- **The finance ledger was 80% of the save.** It is now one chunk per year. A 20-season save went from 8.3 MB and 1–2 s to 6.4 MB and 0.3–0.5 s.
- Tried and rejected: multi-row `INSERT` statements and a JSON bulk insert through `json_each`. Both were slower with `Microsoft.Data.Sqlite` (2.4 s and 1.3 s against 1.0 s).
- **A damaged save could not be moved aside.** Reading a file that is not a database left its connection open. It is now closed before the error is reported.
- **The world hash missed state** (names, potential, contract start dates, inbox contents, match events, season tables). It now covers everything the save holds, and a reflection-based comparison in the tests catches anything it still misses.

### Known limits

- **Late-career saves are over the 1 s target** on the reference machine (about 0.75–2 s by the ×2.5 factor). S3 saves on a background thread from a snapshot, so the game will not freeze. M3's incremental saves (only changed rows; history chunks written once) are the planned fix. Skipping the read-back check for autosaves would save another ~165 ms.
- The read-back check runs on the writing connection, so it checks the mapping and SQLite's structure, not the bytes after the operating system's flush.
- Loading a save again restarts that save's journal: an earlier play from the same save is not kept.
- `replay --until` stops before the next command, so a Continue that crosses the date runs to its end.
- No golden saves or migrations yet: they start with the first released schema version.
- The report-a-problem bundle (a zip of save, journal and versions) needs the desktop app.

## Next slice

S3, the Avalonia desktop shell. It puts a UI on the session: navigation, inbox, squad, tactics, live match, tables, finances, staff, delegation, transfers, stadium, board and jobs screens, with Continue and saving on a background thread.
