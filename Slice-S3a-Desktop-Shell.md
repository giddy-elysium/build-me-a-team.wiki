# Slice S3a: Desktop Shell

S3a is the first playable window. You can start or load a career, read and answer the inbox, press Continue, look at your squad and the league tables, and save. It sits on the `GameSession` and saves from [[Slice S2: Persistence|Slice-S2-Persistence]]. S3 is split in three, each its own pull request:

| Part | Contents |
|---|---|
| **S3a (this page)** | The app, the start screen (new career, load a save), the shell with navigation and Continue, inbox with decisions, squad, league tables and fixtures, manual saves and autosaves |
| S3b | Club screens: tactics and line-up, staff, delegation, transfers and loans, stadium, board, jobs, finances |
| S3c | Live match commentary with substitutions and tactic changes; saving from a snapshot on a background thread |

**Status:** in progress on branch `feature/s3a-desktop-shell`.

## Scope

| In S3a | Later |
|---|---|
| Avalonia 12 desktop app (`Clubhouse.Desktop`), Fluent theme, follows the system's light or dark mode | Custom theming, skins, font size setting |
| View-models in a separate library (`Clubhouse.App`) with no Avalonia types, tested with the other tests | |
| Start screen: careers and their saves (recovered and unreadable saves marked), new career (name, club by division, or start unemployed), load | Custom starting databases (M5) |
| Shell: club, manager, date and balance at the top; navigation on the left; Continue and Save | Keyboard shortcuts beyond the defaults, search |
| Continue runs on a background thread; the window stays responsive and shows the date as days pass | Cancelling a long Continue part-way |
| Inbox: newest first, unread in bold, category, the message, Approve and Reject on decisions | Filters, archiving |
| Squad: a sortable, virtualised grid with position, age, ability, potential, fitness, morale, wage, contract end and availability | Player profile screen, comparisons |
| League tables for each division, with the player's club highlighted; the club's fixtures and results | Form guide, top scorers, history |
| Manual save with a name; weekly autosaves; the last autosave error shown if one failed | Save on exit prompts |

## Design

### Projects

```
Clubhouse.Desktop  (Avalonia: views, App, window; WinExe)
      │ binds to
Clubhouse.App      (view-models, CommunityToolkit.Mvvm; no Avalonia types)
      │ commands and reads
Clubhouse.Core + Clubhouse.Data
```

Keeping view-models free of Avalonia means the existing xUnit tests cover the screen logic: what the start screen lists, what Continue does, what an Approve button sends. `Clubhouse.Desktop.Tests` uses Avalonia's headless platform (which needs xUnit v3, hence its own project) to check that every view loads and binds.

### Threads

The world has one writer. Every command, including Continue, runs on one background worker, one at a time. While a command runs, the screens don't read the world; they show the date the worker reports as each day passes. When the command finishes, the shell refreshes the screens on the UI thread. This is simple and safe at this size. S3c adds a snapshot so saving no longer blocks the next command.

### Every change is a command

Anything that changes the world goes through `GameSession.Execute`, so the journal can replay it. That includes small things: opening an unread inbox item marks it read, which is part of the world, so it is a `MarkRead` command.

## Acceptance

There are no new AC IDs; S3a puts the M1 checklist's first items in front of the player.

| Check | Test |
|---|---|
| Start a career at a chosen club, Continue, answer a decision, save, close, load: the world is the same | View-model test through `CareerStore` and `SavedGame` |
| Continue does not block the UI thread, and the screens refresh when it stops | View-model test with a fake dispatcher; manual check in the app |
| The start screen marks recovered and unreadable saves | View-model test |
| Every view loads and binds without errors | Headless test per view |
| Marking an item read replays the same | Journal round trip for `MarkRead` |
