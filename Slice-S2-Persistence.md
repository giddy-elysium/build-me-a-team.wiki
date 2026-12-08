# Slice S2: Persistence

S2 makes a career survive closing the game. It adds SQLite saves, autosaves, crash recovery, several careers side by side, and a log of the player's commands that can be replayed to reproduce a bug. It builds on S1, S1b and S1c. The acceptance criteria are AC-24 to AC-27 in [[Milestones and Acceptance Criteria|Milestones-and-Acceptance-Criteria]], and AC-03's "rollover → save → load → rollover" case.

**Status:** in progress on branch `feature/s2-persistence`.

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
| Players, managers and staff share the `person` table, with `player`, `manager` and `staff` tables for the kind-specific columns | IDs are shared across kinds already |

Dates are stored as day numbers. Doubles are stored as SQLite `REAL`, which is the same 64-bit value, so a load gives back exactly what was saved.

### Writing a save safely

1. Write `slot.db.tmp` in one transaction, with the journal off (fast; the file is thrown away if anything fails).
2. Run `PRAGMA integrity_check`, then load the file back and compare its world hash with the one in memory.
3. `File.Replace(tmp, slot.db, slot.db.bak)`: an atomic swap that keeps the previous save as `.bak`. The first save of a slot is a plain move.

If the game stops at any point, either the old `slot.db` is intact or `slot.db.bak` is. On opening a career, stray `*.tmp` files are deleted and a missing `slot.db` is restored from `.bak`. The save list marks a restored slot as recovered.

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

## Next slice

S3, the Avalonia desktop shell, once S2 is merged.
