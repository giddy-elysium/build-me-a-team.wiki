# Clubhouse

Clubhouse is the working title for an original, illustrated, single-player football club management and tycoon game for Windows.

You run the whole club: first team, recruitment, staff, finances and the stadium. The board sets your budget and can sack you, and your career carries on in the same living world when it does.

**Stack:** C# / .NET 10 LTS · SQLite saves · Avalonia desktop UI · simulation core independent of UI and storage, with a headless runner.

**Scale ambition:** the game starts with 3 fictional divisions. It is designed to grow to a modern-scale world of dozens of nations, thousands of clubs and 300k+ people.

## Design

1. [[Design Brief and Normal Week|Design-Brief-and-Normal-Week]]: pillars, the player's role, delegation, a normal week of play, matchday, stadium.
2. [[League Format and Board Oversight|League-Format-and-Board-Oversight]]: the pyramid, fixtures, tie-breakers, finances, board expectations, confidence, dismissal, re-employment.
3. [[Architecture and Database|Architecture-and-Database]]: module boundaries, calendar, match events, persistence, idempotency, bug reproduction, save compatibility, schema, performance targets.
4. [[Milestones and Acceptance Criteria|Milestones-and-Acceptance-Criteria]]: dependency graph, milestones, and Given/When/Then criteria.
5. [[First Implementation Slice|First-Implementation-Slice]]: scope, expected behaviour, Windows verification and results.
6. [[Slice S1b: Club Control|Slice-S1b-Club-Control]]: staff, delegation, inbox, board and career: rules, results and known limits.
7. [[Slice S1c: Market and Stadium|Slice-S1c-Market-and-Stadium]]: transfers, loans, scouting accuracy and stand expansions.
8. [[Slice S2: Persistence|Slice-S2-Persistence]]: saves, autosaves, crash recovery, careers, command journal and replay.
9. [[Slice S3a: Desktop Shell|Slice-S3a-Desktop-Shell]]: the first playable window: start or load a career, inbox, Continue, squad, tables, saves.
10. [[Slice S3b: Club Screens|Slice-S3b-Club-Screens]]: tactics and line-up, staff, scouting, transfers, loans, finances, stadium, board, career and jobs.
10. [[Game Screen Design|Game-Screen-Design]]: layout, navigation and icon options for the game screen, what was decided and why.
13. [[Club Grounds and Footprint|Club-Grounds-and-Footprint]]: later idea: stands with corners and tiers, buying land plot by plot, and facilities with a decision matrix.

## Plans for the milestones

In order of dependency (M6 needs only M2, so it can come before M5):

1. [[M1: First playable release|Plan-M1-First-Playable]]: balance for a whole career, missing views, the first release and its save format.
2. [[M2: Department depth|Plan-M2-Department-Depth]]: training, academy, scouting, medical, commercial, contracts and transfers, board meetings.
3. [[M3: Scale foundations|Plan-M3-Scale-Foundations]]: large-world benchmark, detail levels, cold history, incremental saves, fast search.
4. [[M4: Competitions|Plan-M4-Competitions]]: extra time and penalties, a domestic cup, play-offs, a non-league feeder.
5. [[M6: Grounds and footprint|Plan-M6-Grounds-and-Footprint]]: stadium corners, tiers and roofs (M6a, in review), then the [[Infrastructure Design|Infrastructure-Design]]: stadium facilities, the club estate, training and academy, construction, financing and relocation, in seven phases, then [[Heritage and Legacy|Heritage-and-Legacy-Design]] (Phase 8): identity, naming rights, museum and legends, events and hosting, supporters, masterplans, history and legacy. [[Grounds and Calendar 2.0|Grounds-and-Calendar-2.0-Design]] (proposed) makes the Grounds screens and the Calendar illustrated and interactive, and brings forward the project lifecycle, revenue models and history snapshots.
6. [[M5: Multi-nation world|Plan-M5-Multi-Nation-World]]: nations, international transfers, continental competitions, importing a database.

[[Assumptions and Decisions|Assumptions-and-Decisions]] covers the football, UX and technology assumptions, and which decisions are expensive to reverse.

## Status

| Milestone | State |
|---|---|
| Design | Drafted |
| S1: core simulation slice (headless) | Done: 24/24 tests and 20-season benchmark pass ([[results|First-Implementation-Slice]]), merged (#1) |
| S1b: club control (staff, delegation, board, career) | Done: 53/53 tests and 20-season benchmark pass ([[results|Slice-S1b-Club-Control]]), merged (#3) |
| Repository foundations (CI, linting, changelog, contributing) | Done, merged (#2) |
| S1c: market and stadium (transfers, loans, scouting, stand expansion) | Done: 72/72 tests and 20-season benchmark pass ([[results|Slice-S1c-Market-and-Stadium]]), merged (#10) |
| S2: persistence (saves, recovery, careers, command journal, replay) | Done: 130/130 tests and 20-season benchmark pass ([[results|Slice-S2-Persistence]]), merged (#11) |
| S3a: desktop shell (start screen, inbox, Continue, squad, tables, saves) | Done, merged (#13) ([[results|Slice-S3a-Desktop-Shell]]) |
| Game screen design (layout, navigation, icons, design system) | Decided: the mix, Map 1 navigation, Line icons, area and kit colours ([[options and decisions|Game-Screen-Design]]). Design system in [PR #14](https://github.com/giddy-elysium/build-me-a-team/pull/14); shell rebuilt in [PR #15](https://github.com/giddy-elysium/build-me-a-team/pull/15) |
| S3b: club screens (tactics, staff, scouting, transfers, loans, finances, stadium, board, career) | Done, merged (#19) ([[details|Slice-S3b-Club-Screens]]) |
| S3c: live match and background saving | In review ([[details|Slice-S3c-Match-Centre]]) |
| M1 to M6 | Planned ([[M1|Plan-M1-First-Playable]], [[M2|Plan-M2-Department-Depth]], [[M3|Plan-M3-Scale-Foundations]], [[M4|Plan-M4-Competitions]], [[M5|Plan-M5-Multi-Nation-World]], [[M6|Plan-M6-Grounds-and-Footprint]]) |
