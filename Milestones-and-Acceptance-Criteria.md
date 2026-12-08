# Milestones and Acceptance Criteria

## Dependency graph

```
S1 Core sim slice (headless) ──► S2 Persistence & recovery ──► S3 Desktop shell ──► M1 First playable
        │                                │                            │
        └──► S1b Staff/delegation/board ─┴──► S1c Transfers/stadium ──┘
M1 ──► M2 Department depth ──► M3 Scale foundations ──► M4 Competitions ──► M5 Multi-nation world
         └──► M6 Grounds and footprint (proposed)
```

| Milestone | Contents | Depends on |
|---|---|---|
| **S1 – Core simulation slice** | World generator (1 nation, 3 divisions, 68 clubs), calendar and daily pipeline, fixtures, match engine with event stream, derived stats/commentary/discipline/injuries, tables with tie-breakers, season rollover with promotion/relegation, AI team selection, wage runs, operation ledger, headless runner, 20-season benchmark | — |
| **S1b – Club control** | Staff roles and contracts, hire/fire with severance, vacancies reduce department quality, delegation modes and approval limits, inbox, board expectations/confidence/dismissal, unemployment, job applications and offers, AI manager hiring | S1 |
| **S1c – Market and stadium** | Transfers (permanent, free), loans, contract renewals, AI buying/selling, scouting accuracy by scout quality, four-stand stadium, stand expansion project with cost, duration, closure and capacity/income effect | S1 |
| **S2 – Persistence** | SQLite save schema v1, manual saves, autosave rotation, atomic write, recovery, multiple careers, command journal, replay command, world hash | S1 |
| **S3 – Desktop shell** | Avalonia app: navigation, inbox, squad, tactics, live match commentary with subs/tactic changes, tables, finances, staff, delegation, transfers, stadium screen, board screen, jobs screen; background-thread Continue | S1b, S1c, S2 |
| **M1 – First playable release** | All of the above, integrated and balanced for a full career | S3 |
| **M2 – Department depth** | Academy (youth intake quality from facilities and staff, youth contracts), scouting assignments and knowledge, medical (injury types, rehab risk choices), commercial (ticket pricing, sponsors), training plans, contract clauses, transfer instalments, board meetings and negotiation | M1 |
| **M3 – Scale foundations** | Incremental saves, cold history archival, Light/Dormant detail levels, compact storage, virtualised 300k-row player search, large-world benchmark | M1 |
| **M4 – Competitions** | Domestic cup (draws, replays/penalties), promotion play-offs, non-league feeder tier, extra time and penalties in the engine | M1 |
| **M6 – Grounds and footprint** (proposed) | Stadium corners (NE, SE, SW, NW), tiers and roofs; land bought one grid plot at a time; facilities (training pitch, academy, club shop, hotel, car park, fan zone, railway station with the council) with a decision matrix; AI clubs build too. See [[Club Grounds and Footprint|Club-Grounds-and-Footprint]] | M2 |
| **M5 – Multi-nation world** | Multiple nations, international transfers, work permits, continental competitions, custom database import with validator | M3, M4 |

## Acceptance criteria (Given / When / Then)

Each criterion maps to an automated test in `tests/Clubhouse.Tests/Acceptance`. Criteria marked **[UI]** are also checked manually in the desktop app.

### Season, promotion and relegation

**AC-01 Season completes.** *Given* a new world on 1 July 2026, *when* time advances to the end of the season, *then* every division has played a complete double round-robin (each club plays every other club home and away exactly once), and the table equals a table rebuilt from results.

**AC-02 Promotion and relegation.** *Given* a finished season, *when* rollover runs, *then*:
- the top 3 of tiers 2 and 3 move up
- the bottom 3 of tiers 1 and 2 move down
- every division keeps its configured size
- honours record champions, promoted and relegated clubs

**AC-03 Rollover is idempotent.** *Given* a finished season, *when* rollover runs twice (or rollover → save → load → rollover), *then* the world hash is identical, each club has exactly one wage payment per month, there is exactly one fixture set per competition and season, and no club moved twice.

**AC-04 Next season is playable in the same save.** *Given* a rolled-over world, *when* the player continues, *then* new fixtures exist for the new season and the player's club plays in its new division.

**AC-05 Promotion changes economics.** *Given* a club promoted from tier 3 to tier 2, *when* rollover completes, *then* its TV income for the new season and its wage budget are higher than before, and the board's expectation reflects the new division.

**AC-06 Relegation keeps commitments.** *Given* a relegated club, *when* rollover completes, *then*:
- existing contracts and wages are unchanged
- its balance carries over, including any negative balance
- its central income drops
- its wage budget is reduced

### Staff and delegation

**AC-07 Hire staff.** *Given* a vacancy for Head Physio and an available candidate, *when* the player hires the candidate within the wage budget, *then* a contract exists, monthly wages include the new salary, and the medical department's quality rises from its vacancy level.

**AC-08 Dismiss staff with severance.** *Given* a coach with 18 months left on £2,000/week, *when* the player dismisses them, *then* the contract is terminated, severance of min(remaining, 12 months) × 100% is paid once as a `Severance` transaction, and the role becomes vacant.

**AC-09 Vacancy degrades a department.** *Given* no head physio, *when* injured players recover, *then* recovery takes longer than with a competent physio, and the inbox warns about the vacancy.

**AC-10 Delegated selection.** *Given* first-team selection delegated to the assistant (Automatic), *when* a match day arrives, *then* the assistant picks a valid XI without player input and the department log records the decision.

**AC-11 Approval limit.** *Given* transfers delegated with a £500k approval limit, *when* the delegate wants to bid £800k, *then* an inbox decision is created instead of a bid, and Continue stops on it.

**AC-12 Take control.** *Given* a department in Automatic mode, *when* the player switches it to Manual, *then* no further delegate actions occur in that department.

### Transfers

**AC-13 Permanent transfer.** *Given* a bid the selling club accepts and enough transfer budget, *when* the transfer completes, *then*:
- the fee leaves the buyer's balance and arrives at the seller's balance exactly once
- the player's old contract is terminated and a new one is active
- the transfer appears in history

**AC-14 Transfer budget enforced.** *Given* a bid larger than the remaining transfer budget, *when* the player submits it, *then* it is rejected with a reason.

**AC-15 Window enforced.** *Given* the transfer window is closed, *when* a bid for a contracted player is made, *then* it is rejected. Free agents can still be signed.

### Stadium

**AC-16 Start a stand expansion.** *Given* a club with £3m and an expansion project costing £2m that runs 120 days and adds 2,000 seats, *when* the player starts it, *then*:
- £2m is paid once
- the stand shows "Under construction" with part of it closed
- matchday capacity drops during construction

**AC-17 Completion increases income.** *Given* the expansion completes, *when* the next home match is played with demand above the old capacity, *then* the stand capacity is 2,000 higher and the gate receipts exceed those of a comparable match before the expansion.

**AC-18 Board approval threshold.** *Given* a project above the player's spending authority, *when* the player requests it, *then* the board approves or rejects it depending on finances and confidence, and gives the reason.

### Board, dismissal and re-employment

**AC-19 Board feedback.** *Given* a month end, *when* the board review runs, *then* the inbox contains an update with the results, finances and objectives components and a specific reason for each.

**AC-20 Dismissal.** *Given* a club where the player's confidence falls below 20 and the ultimatum expires, *when* the next weekly review runs, *then* the player is dismissed, the letter states the triggering rule and component scores, and the career history records the stint.

**AC-21 Club continues after dismissal.** *Given* the player was dismissed, *when* 30 days pass, *then* the club has a new manager, and its squad, staff contracts, balance and stadium projects are unchanged except for normal simulation.

**AC-22 Unemployed time advances.** *Given* an unemployed player, *when* they press Continue, *then* the world simulates normally and vacancies are listed.

**AC-23 Re-employment.** *Given* an unemployed player with suitable reputation and an open vacancy, *when* they apply and the club's evaluation ranks them first, *then* an offer arrives. On acceptance, the player manages the new club in the same world, and the old club's history is intact.

### Saves

**AC-24 Save and load round-trip.** *Given* any world, *when* it is saved and loaded, *then* the world hash is identical.

**AC-25 Interrupted save recovery.** *Given* a save is interrupted after the temporary file is written but before the swap (or the tmp file is truncated), *when* the game starts, *then* the previous save loads intact, the tmp file is cleaned up, and the save list shows the recovery.

**AC-26 Determinism.** *Given* the same save and the same command journal, *when* it is replayed twice, *then* every daily world hash matches.

**AC-27 Schema version.** *Given* a save with a newer schema version than the game supports, *when* it is loaded, *then* it is refused with a clear message, and the file is not modified.

### Long-run plausibility (headless)

**AC-28 20-season run.** *Given* a new world, *when* 20 seasons are simulated headless, *then*:
- division sizes are constant
- every season has a complete fixture list
- every club has between 18 and 40 contracted players at each season start
- no balance overflow or NaN appears
- youth intake and retirements keep the player population within ±25% of the start
- every club has a manager for at least 95% of days
- save size growth stays within target

## M1 "first playable" exit checklist

- Take over a club, hire or fire staff, set delegation, manage squad and budget, play matches live or instantly, make transfers, start a stadium upgrade (AC-07–AC-18).
- Finish a season, see promotion and relegation happen, and play the next season in the same save (AC-01–AC-06, AC-24).
- Get sacked and take another job without restarting the world (AC-19–AC-23).
- All acceptance tests pass. Benchmarks are within targets.
