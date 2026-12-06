# League Format and Board Oversight

## Starting world (fictional nation: "Albion Reach")

| Tier | Division | Clubs | Rounds | Promotion | Relegation |
|---|---|---|---|---|---|
| 1 | Premier Division | 20 | 38 | — (champion) | bottom 3 |
| 2 | Championship Division | 24 | 46 | top 3 automatic | bottom 3 |
| 3 | First Division | 24 | 46 | top 3 automatic | — (bottom of the pyramid; no relegation in M1) |

68 clubs in total. In later milestones, tier 3 gets play-offs (positions 3–6 compete for the last promotion slot) and a regional non-league feeder.

### Configuration

All of this is **data, not code**. A `CompetitionRules` record holds:

- division size and number of rounds (double round-robin by default; `k`-legs supported)
- points for a win, draw and loss
- ordered tie-breaker list: `Points, GoalDifference, GoalsFor, HeadToHeadPoints, HeadToHeadGoalDifference, AwayGoals, Lots`
- `PromotionSlots`, `RelegationSlots`, and `PlayoffSlots` (M4)
- `SeasonStart` and `SeasonEnd` month/day, the match weekday, and midweek round slots
- yellow-card ban threshold, red-card ban lengths
- squad and substitution limits

Movement rules are defined **between** adjacent tiers: `(upper division, lower division, slots down, slots up)`. Validation at world load checks that slots match. The two numbers must agree so that division sizes stay constant. A season-end assertion confirms each division still has its configured size.

### Fixtures

- Circle-method double round-robin. Home and away alternate as far as possible, with no more than 2 consecutive home or away games except at the season's turn.
- Rounds land on Saturdays. Midweek rounds (Tuesday/Wednesday) are inserted when there are more rounds than weekends.
- Fixtures are generated **once per season** inside the rollover job. They are keyed by `(seasonId, competitionId)`, so generating twice is a no-op (see [[Architecture and Database|Architecture-and-Database]], *Operation ledger*).
- The fixture order is shuffled with a seed derived from `(worldSeed, seasonYear, competitionId)`, so it is reproducible.

### League table

- Updated from match results only, never edited directly. A table can always be rebuilt from results, and the tests compare the rebuilt table with the incremental one.
- Sorted by the configured tie-breakers. "Lots" uses a seeded hash, so it gives the same order every time it is recomputed.

## Club finances (affects board behaviour)

| Income | Driver |
|---|---|
| Gate receipts | Attendance × ticket price. Attendance depends on capacity, reputation, form, division and open stands |
| TV / central distribution | Fixed amount per division, plus merit payment by final position |
| Commercial | Base by reputation and division. A commercial manager's quality multiplies it (M1: simple multiplier) |
| Player sales | Transfer fees |

| Expense | Driver |
|---|---|
| Player wages | Monthly wage run |
| Staff wages | Monthly wage run |
| Transfer fees | Paid at signing. Instalments come in M2 |
| Construction | Paid at project start (M1). Staged payments in M2 |
| Maintenance | Monthly, by stadium capacity and condition |
| Severance | Remaining-contract payoff when dismissing staff (configurable %, default 100% capped at 12 months) |

**Promotion and relegation effects**

- Promotion: TV money jumps (about 3× from tier 3 to 2 and about 4× from tier 2 to 1). The board raises the wage budget, players ask for higher wages, and attendance and ticket prices rise.
- Relegation: TV money drops. Contracts **stay as they are** (no relegation wage cuts in M1; relegation clauses come in M2) and debts remain. The board cuts the wage budget for next season, so the club may be *over budget*, and the board then expects wages to come down.

## Board oversight

### Board composition

The board is a club-level entity with:

- **Ambition** (1–20)
- **Patience** (1–20)
- **Financial prudence** (1–20)
- **Wealth / backing**: how much it will inject or tolerate as loss

### Setting expectations (each pre-season)

The board predicts where the club should finish. The squad strength rank inside the division is computed from the average "current ability" of the best XI plus depth, then adjusted by:

| Situation | Typical objective |
|---|---|
| Newly promoted, low resources | "Avoid relegation" (finish ≥ the first safe position) **and** "Keep wages within budget" |
| Mid-ranked squad | "Finish in the top half" or "Finish above position N" |
| Top-3 squad in a lower division, wealthy board | "Achieve promotion" |
| Top squad in tier 1 | "Win the league" / "Finish top 3" |
| Club in financial trouble (balance < 0 or wages > budget) | an additional "Reduce wage bill to ≤ X" objective |

Each objective has:

- a **type**
- a **target**
- an **importance**: Critical, Important or Desirable
- a **deadline** (season end by default)

The player accepts the objectives when hired or at the pre-season meeting.

### Board confidence

Confidence is a value from 0 to 100, kept as three components that are shown to the player:

- **Results** (weight about 60%): expected points per game vs. actual, using a rolling window. Recent form counts more.
- **Finances** (about 25%):
  - wage spend vs. the wage budget
  - bank balance trend
  - going over the transfer budget (hard penalty)
- **Objectives** (about 15%): projected outcome of each objective, using the current table position against the target.

The weighted target is computed weekly. Confidence moves toward it with inertia scaled by board patience. Big events (a derby loss, record sale, relegation) give one-off nudges.

### Feedback to the player

- **Monthly board update** in the inbox, with each component's trend and the specific reason, for example: *"Results: 8 points from the last 6 games is below what we expect of this squad (we projected 10). Finances: wage spend is 112% of budget."*
- **Warning** when confidence < 35: *"The board is concerned…"* with the objective at risk named.
- **Ultimatum** when confidence < 20: *"Improve results in the next N matches"*. The window N is set by board patience, from 3 to 6.

### Dismissal rules

The board **dismisses** the player when any of these holds:

1. An ultimatum window ends and confidence is still < 20.
2. A **Critical** objective is mathematically failed and confidence is < 50. Example: relegated when the objective was "avoid relegation".
3. Season end: confidence is < 30, or a Critical objective was failed.
4. A severe financial breach: wage spend > 130% of budget for 2 consecutive months **after a warning**.

Protection: no dismissal in the first 8 league matches of a new appointment, unless rule 4 applies.

### Dismissal letter

The letter lists the triggering rule, the objective statuses, the component scores and a short summary (results, finances). It also states the **compensation** paid to the player (remaining contract, capped by board wealth). The player's contract terms are recorded in the manager career history.

### After dismissal: the club

- The club appoints a caretaker (the assistant manager, or the best coach) the same day. A permanent manager is hired within 7–21 days from unemployed managers and AI candidates, weighted by reputation.
- Squad, staff, contracts, finances, stadium projects and history are unchanged. Stadium construction continues.

### After dismissal: the player

- **Manager reputation** (0–10000) changes with results relative to expectations, trophies and promotions. The dismissal itself is a small penalty, larger if the club was over-achieving financially.
- **Applications**: the player can apply to any vacancy. Each club's board scores applicants:

  `score = reputationFit + recordVsExpectation + experience (matches managed, tier reached) + recentForm − unemploymentDecay + noise(seeded)`

  A club only offers a job if the player beats its shortlist threshold and ranks first among candidates. Higher-tier clubs require higher reputation.
- **Unsolicited offers**: when a vacancy opens at a club whose required reputation is ≤ the player's (plus a margin), the player can be approached.
- Time advances normally while the player is unemployed. The player's inbox still receives world news.
