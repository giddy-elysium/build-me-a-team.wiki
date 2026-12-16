# Plan: M5 Multi-Nation World

**Status:** planned, not started. **Depends on:** [[M3|Plan-M3-Scale-Foundations]] (detail levels, cold history, incremental saves, search) and [[M4|Plan-M4-Competitions]] (knockout rounds, two-legged ties, neutral venues).

M5 is the world the [[scale assumption|Assumptions-and-Decisions]] was made for: dozens of nations, thousands of clubs and 300k+ people, with players moving between countries and the best clubs meeting in continental competitions. It comes last because it needs M3's engine and M4's competition machinery. It is numbered M5 but listed after M6 because M6 depends only on M2.

## Where we start

- One fictional nation, Albion Reach, with three divisions (and M4's cup, play-offs and feeder).
- M3's synthetic large world proves the targets but has placeholder nations without their own rules.
- IDs are typed 32-bit integers, never reused, and starting-database entities keep their source IDs, so an imported database can be referred to from saves, logs and mods.

## Slices

### M5a: Nations

- A **nation** owns its pyramid, competitions, calendar (season start, transfer windows, youth intake date) and rules (squad and registration rules, foreign-player limits).
- People have a **nationality** (and a second one where it applies) and a birthplace.
- One currency in M5, with prices scaled by each nation's economic level. Real exchange rates are out of scope.
- The generator builds fictional nations with their own names, club names and player names.

### M5b: Choosing the world at the start

- When starting a career, the player chooses which nations run at **Full** detail. The others run at **Light** or **Dormant** (M3b).
- The start screen shows the cost of each choice (expected speed and memory).
- A nation's detail level can't change mid-career in M5.

### M5c: International transfers

- Clubs scout and buy abroad. AI markets look abroad in proportion to their reputation and budget.
- **Work permits** or registration rules per nation: some players need one, judged on international caps or ability. A refusal is explained.
- Scouting by region (M2c, if done): knowledge of a foreign league starts low.
- Loans and free agents across borders.

### M5d: Continental competitions

- Club competitions across nations: qualifying rounds, a group stage, knockout rounds (M4's two-legged ties and neutral final).
- **Qualification** from league positions and cup winners, with places per nation set by a **coefficient** earned from results.
- Prize money and TV money, and the fixture calendar shared with each nation's league and cup.
- Light nations' clubs take part through Light results.

### M5e: Importing a custom database

- A documented import format (proposed: a set of CSV or JSON files, or a SQLite file) for nations, competitions, clubs, people, contracts and stadiums.
- A **validator** in the headless runner (`validate-db`) that reports every problem with its line and a fix: missing references, impossible dates, squads too small, rules that don't add up.
- Imported entities keep their source IDs. A career records the database's ID and hash in `career.json` (already planned in [[Architecture|Architecture-and-Database]]).

### M5f: Large-world verification

- A generated world at full size (40 nations, 3k clubs, 300k people, 6 Full nations) meets every large-world target in M3.
- 20-season plausibility across nations: every nation keeps its divisions full, coefficients don't run away, player populations stay stable.

## New acceptance criteria

**AC-90 Nations keep their own calendars.** *Given* two nations with different season starts and windows, *when* a year runs, *then* each nation's rollover, windows and youth intake happen on its own dates.

**AC-91 Detail chosen at the start holds.** *Given* a career started with three Full nations, *when* a season runs, *then* those nations play full matches, the others play at the chosen detail, and the targets are met.

**AC-92 Work permits apply.** *Given* a player who needs a permit and doesn't qualify, *when* a club in that nation bids for him, *then* the move is refused with the reason.

**AC-93 Continental competition completes.** *Given* qualified clubs from several nations, *when* a season runs, *then* the competition has a winner, every tie finished, and no club played two matches on one day across all its competitions.

**AC-94 Coefficients change places.** *Given* several seasons, *when* one nation's clubs do well in continental play, *then* its coefficient and number of places rise in later seasons.

**AC-95 Imports are validated.** *Given* a database with a broken reference, *when* `validate-db` runs, *then* it names the file, the record and the problem, and the game refuses to start a career from it. *Given* a valid database, *then* a career starts and its source IDs are kept.

**AC-96 The full-size world holds up.** *Given* the full-size generated world, *when* 20 seasons run headless, *then* AC-28 holds in every nation and every large-world target is met.

## Exit checklist

- AC-90 to AC-96 pass; earlier criteria still pass.
- A hand-played career that moves to a club in another nation and plays in a continental competition.
- The import format is documented in the wiki, with an example database that passes the validator.

## Out of scope for M5

From the [[design brief|Design-Brief-and-Normal-Week]]: international management (national teams), press conferences and player conversations, and owner takeovers. They can follow as their own milestones.

## Risks and open questions

- Fictional names for dozens of nations need a generator good enough not to repeat or sound silly.
- Which import format? CSV is easy to edit by hand; SQLite is one file and fast; JSON sits in between.
- National teams aren't in M5, but international caps feed work permits. Caps could be generated from ability until national teams exist.
