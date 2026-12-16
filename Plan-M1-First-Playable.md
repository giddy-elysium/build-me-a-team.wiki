# Plan: M1 First Playable Release

**Status:** planned, not started. **Depends on:** S3 (S3c in review). **Next:** [[M2|Plan-M2-Department-Depth]], [[M3|Plan-M3-Scale-Foundations]], [[M4|Plan-M4-Competitions]].

M1 turns the slices into a game someone else can install and play for a whole career. Little new is added. The work is a full career played by a person, the balance problems the slices left open, the rough edges in the app, and a release that can be installed and supported.

## Where we start

Everything in the [[M1 exit checklist|Milestones-and-Acceptance-Criteria]] can already be done: take over a club, staff, delegation, squad, transfers, loans, stadium, live or instant matches, promotion and relegation, getting sacked and re-employed, saves. AC-01 to AC-28 have tests. What is missing:

- **Balance.** Clubs only get richer: the poorest club has £23m after 20 seasons. Transfer fees inflate from £200m to £640m a season. Abilities creep up (+1.3 in tier 1, +1.7 in tier 3 over 20 seasons). See the known limits of [[S1|First-Implementation-Slice]], [[S1b|Slice-S1b-Club-Control]] and [[S1c|Slice-S1c-Market-and-Stadium]].
- **The human career is not benchmarked.** The 20-season benchmark runs AI clubs only. The headless `career` command plays one career with everything delegated.
- **Rough edges** in the app, such as "24th of 24" in the top bar before a ball is kicked.
- **No release.** No installer, no released save format, no way for a player to send a bug report.

## Slices

### M1a: Balance for a whole career

| Problem | Change | Check |
|---|---|---|
| Clubs only get richer | Boards release part of a healthy balance into the transfer budget; running costs grow with ground size and division; fewer free cash sources at the top | Plausibility: the median club balance stays within a band over 20 seasons, and some clubs are in debt in most seasons |
| Fee inflation | Fees follow the division's measured level (as wages do since S1b), not raw ability | Total fees per season stay within ±30% of season 1 |
| Ability creep | Rebalance development and decline | New plausibility check: the best-XI average per tier drifts by at most ±0.5 over 20 seasons |
| Long unemployment | After a long spell out of work, lower-league and caretaker offers | The `career --seed 42` case gets an offer within two seasons |
| Home and away runs | The fixture generator guarantees no more than two home or two away games in a row | A test over every division and season |

New headless command `careers --seeds 1-20 --seasons 10`: plays 20 human careers with delegation on (and a "hands-on" variant that resolves every decision) and prints how many were sacked, re-employed, promoted and relegated, with the median balance. It runs in CI next to the 20-season benchmark.

### M1b: Rough edges and missing views

- The table and the top bar before the first match: no position, or "pre-season".
- A **player profile** page (from S3b's "left for later"): attributes, history, contract, injuries, transfers.
- A **match report**: the stored events as a page from Fixtures and Home, with player ratings derived from the event stream (`Ratings.From(events)` in [[Architecture|Architecture-and-Database]]).
- **Opposition report** before a match (the Thursday item in [[A normal week|Design-Brief-and-Normal-Week]]): form, likely XI, key players.
- **Settings**: autosave on or off and how often, default match speed, whether Continue stops for matches.
- Watched matches: turn the assistant's substitutions off (from S3c's "left for later").
- A playthrough log: every friction point found while playing a full career, fixed or ticketed.

### M1c: Release

- **Save schema v1 is frozen.** Since S2, v1 can still change in place; from the release on, every change needs a new version and a migration. Add the migration framework (one class per version step, run on load, original file left untouched) and **golden saves**: a save from each released version, loaded by every later build in CI.
- **Installer**: a self-contained, single-file Windows build, published by the release workflow from a `v*` tag, with a version shown on the start screen.
- **Report a problem**: from the app, a zip of the latest save, its journal, the game version and the log. The headless `replay` reproduces it (S2 known limit).
- **Crash handling**: unhandled exceptions are logged and the player is offered the latest autosave.
- **Performance gate**: CI stores the benchmark baseline and fails on a regression of more than 20% (the rule in [[Architecture|Architecture-and-Database]]).
- **Test runner**: move the test projects to Microsoft.Testing.Platform, so Dependabot's xunit.v3 4.x update (PR #18) can be taken.
- Licence: proprietary, all rights reserved (since PR #15). Add an end-user licence to the installer.

### M1d: Verification

Play two full careers by hand (one with everything delegated, one hands-on) for at least three seasons each, with a promotion or relegation and a sacking in at least one, on the development machine. Check the targets on the reference machine (or by the ×2.5 factor).

## New acceptance criteria

**AC-29 Finances stay plausible.** *Given* 20 simulated seasons, *when* each season ends, *then* the median club balance is within the configured band and at least one club is in debt in most seasons.

**AC-30 Abilities don't drift.** *Given* 20 simulated seasons, *then* the average best-XI ability of each tier changes by at most ±0.5 from season 1.

**AC-31 Human careers survive.** *Given* 20 seeds, *when* a delegated career is played for 10 seasons, *then* no run throws, every run ends employed or with open applications, and the world passes AC-28.

**AC-32 Old saves load.** *Given* a golden save from each released version, *when* the current build loads it, *then* it loads, migrates if needed, and plays on for a season.

**AC-33 A bug report reproduces.** *Given* a problem report zip, *when* `replay` runs its journal on its save, *then* the world hash matches the one in the report.

## Exit checklist

- The [[M1 exit checklist|Milestones-and-Acceptance-Criteria]], plus AC-29 to AC-33.
- An installer built from a tag, installed on a clean Windows machine, plays a career.
- Two hand-played careers with no blocking problem left open.
- Performance targets met, and the baseline stored in CI.

## Risks and open questions

- Balancing finances, fees and abilities together can take several rounds. The `careers` command and plausibility checks make each round measurable.
- How much of M1b is needed before release, and how much can follow in a patch?
- Does the release need code signing (SmartScreen warns on unsigned installers)?
