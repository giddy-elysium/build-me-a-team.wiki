# Clubhouse

Clubhouse is the working title for an original, text-first, single-player football club management simulator for Windows.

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

[[Assumptions and Decisions|Assumptions-and-Decisions]] covers the football, UX and technology assumptions, and which decisions are expensive to reverse.

## Status

| Milestone | State |
|---|---|
| Design | Drafted |
| S1: core simulation slice (headless) | Done: 24/24 tests and 20-season benchmark pass ([[results|First-Implementation-Slice]]), branch `feature/s1-core-simulation` |
| S1b: club control (staff, delegation, board, career) | Done: 53/53 tests and 20-season benchmark pass ([[results|Slice-S1b-Club-Control]]), branch `feature/s1b-club-control` |
| Repository foundations (CI, linting, changelog, contributing) | Done, branch `feature/repo-foundations` |
| S1c: market and stadium (transfers, loans, scouting, stand expansion) | Done: 72/72 tests and 20-season benchmark pass ([[results|Slice-S1c-Market-and-Stadium]]), branch `feature/s1c-market-and-stadium` |
| S2 / S3 | Not started |
