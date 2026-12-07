# Slice S1b: Club Control (Staff, Delegation, Board, Career)

## Goal

Give the manager a club to run and a board to answer to, while the world carries on around them:

- key staff whose quality changes results
- delegation that decides what happens without the player
- an inbox, and a Continue that stops only when something needs the player
- a board that sets fair expectations, explains itself, and can sack the manager
- a jobs market where AI managers and the player compete, so a career survives dismissal

Everything still runs headless. The screens come in S3.

## Scope

| In | Out (later slices) |
|---|---|
| Five key staff roles per club, with contracts and wages: Assistant Manager, First-Team Coach, Chief Scout, Head Physio, Head of Youth Development | Scouting assignments and scout accuracy (S1c, M2) |
| Hire and dismiss staff, severance, vacancies that weaken departments, AI clubs filling vacancies | Director of football, commercial and stadium staff (M2) |
| Delegation for First team, Recruitment (free agents) and Contracts: Manual, Ask me, Automatic, Automatic (silent), approval limit, department log | Delegated transfer bids (S1c builds on the same approval limit) |
| Inbox with decisions; Continue stops on decisions, board feedback, offers and team selection | Pre-season objective negotiation (M2) |
| Board personality, pre-season objectives, three-component confidence, monthly update, warning, ultimatum, dismissal rules 1–4, protection, dismissal letter | Board approval of stadium projects (S1c) |
| AI manager dismissals and appointments, caretaker, candidate scoring | Managers moving between jobs while employed |
| Player career: start at a club or unemployed, apply, approaches, offers, accept or decline, career history | |
| Headless `career` command | |

## Expected behaviour

- `clubhouse-headless career --seed 7 --seasons 8` plays a career with every department delegated. It prints the board's warnings, end-of-season reviews, dismissal letters, approaches and job offers, then the career record. The same seed prints the same career.
- `benchmark --seasons 20` adds dismissals per season, the unemployed-manager pool and AI staff vacancies to its table, and a breakdown of dismissals by rule.

## How the rules work

### Staff and departments

| Role | What it changes | Vacancy |
|---|---|---|
| Head Physio | Injury lay-off × (1.3 − 0.025 × quality): 0.8× at quality 20, 1.05× at 10 | 1.5× |
| First-Team Coach | Development × (0.75 + 0.025 × quality): 1.0× at quality 10 | quality 4 (0.85×) |
| Head of Youth Development | Youth intake level + (quality − 10) × 0.08 | quality 4 |
| Assistant Manager | How much selection weighs fitness: 0.1 + 0.025 × quality (0.35 at 10) | quality 4: picks tired players |
| Chief Scout | Named delegate for recruitment (accuracy comes with scouting in S1c) | — |

Dismissal pays min(remaining weeks, 52) × weekly wage once, as a `Severance` transaction. Staff contracts that end on 30 June are renewed, except at the player's club when contracts are run manually.

### Delegation

The delegate acts only in the modes that allow it. Above the approval limit (first-year cost) it always asks. Switching a department to Manual cancels its pending proposals at once. In S1b the recruitment delegate signs free agents. Transfer bids arrive in S1c and use the same limit.

### Board

- **Expectations.** Squads are ranked in their division by best-XI ability plus depth. Expected points per game run from 2.15 (strongest) to 0.9 (weakest). The objective follows the rank: win the league, top 3, promotion, top half, avoid relegation (critical), or finish N-th or higher. There is a second objective on wages.
- **Confidence** = 60% results + 25% finances + 15% objectives. It moves toward that target each Sunday, faster with an impatient board.
  - Results: recency-weighted points per game against expectation, over the last 10 matches.
  - Finances: wage spend against budget, measured against the wage bill the manager inherited if that was higher; debt, scaled by the board's prudence.
  - Objectives: projected table position against each target.
- **Dismissal.** The four rules are in [[League Format and Board Oversight|League-Format-and-Board-Oversight]]. A Critical objective counts as failed only once it is mathematically impossible: at least N other clubs already have more points than the club's maximum.

### Jobs market

score = reputation fit + record against expectation + experience + recent form − time out of work + noise

- **Reputation fit** peaks at the club's own reputation. Being below it costs heavily; being above it costs a little.
- AI managers don't apply far below their level.
- A board does not re-hire a manager it dismissed in the last two years.
- Each vacancy adds one fresh AI candidate. Unemployed AI managers retire after 18 months out of work or at 68.

## How to verify on Windows

```powershell
dotnet test -c Release
dotnet run -c Release --project src/Clubhouse.Headless -- career --seed 7 --seasons 8
dotnet run -c Release --project src/Clubhouse.Headless -- benchmark --seasons 20 --seed 1
```

## Results (verified 2026-12-07)

Code is on branch `feature/s1b-club-control`, commit `e3b19ca`. It is built on `feature/repo-foundations` (CI, linting, changelog), which is built on S1.

### Tests

**53 of 53 pass.** Coverage of `Clubhouse.Core`: 97.6% of lines, 90.5% of branches.

| Group | Tests |
|---|---|
| Staff | AC-07 hire (contract, monthly wages, quality), AC-07b refusals, AC-08 severance capped and paid once, AC-09 physio vacancy lengthens injuries and the inbox warns |
| Delegation | AC-10 assistant picks a valid XI and logs it, AC-10b manual line-up, AC-11 approval limit creates a decision and Continue stops, AC-11b signing within the limit, AC-12 Manual stops the delegate at once. Also: Ask me for recruitment, contracts and selection; manual contracts; proposals that lapse; the assistant stepping in |
| Board | AC-19 monthly update with a reason per component, AC-20 dismissal letter and career history, AC-20b protection in the first 8 matches, rule 4 after a warning, inherited overspend excused, objectives that fit the division, mathematical failure |
| Career | AC-21 the club carries on, AC-22 time advances while unemployed, AC-23 apply, offer, accept, history intact. Also: starting unemployed, declining an offer, offers expiring, no re-hire after a recent dismissal, AC-26b determinism with a career |

### Benchmark

`benchmark --seasons 20 --seed 1`: **Plausibility PASS.**

| Metric | S1b | S1 |
|---|---|---|
| Non-match day | avg 0.55 ms, p95 1.47 ms | avg 0.23 ms, p95 0.41 ms |
| Match day | avg 1.97 ms, p95 4.47 ms | avg 1.9 ms, p95 5.2 ms |
| Week | avg 4.8 ms, p95 14.0 ms | avg 3.1 ms, p95 9.5 ms |
| Season | avg 0.27 s, max 0.46 s | avg 0.17 s, max 0.32 s |
| Peak working set | 121 MB | 119 MB |

All are well within the reference targets. The extra cost is the weekly board review and the jobs market.

| Check | Result |
|---|---|
| Dismissals | 219 in 20 seasons (about 11 a season across 68 clubs): 117 at season end, 90 for a critical objective failed, 10 failed ultimatums, 2 wage breaches |
| Manager coverage | A permanent manager on 99.3% of club-days (target ≥ 95%) |
| Unemployed manager pool | 16–31, stable |
| Key-staff vacancies at AI clubs | 0 at every season snapshot |
| Clubs in debt | None |
| Best-XI ability drift | Tier 1: 14.6 → 15.9; tier 3: 9.7 → 11.4 (as in S1) |

### Problems found and fixed during verification

- **Runaway debt in tier 3.** Once real staff wages were added, a tier-3 club's wage bill reached twice its budget. Ability creep had made every renewal dearer, because wages were priced against a fixed tier level and grow with the cube of ability. Wages are now priced against the division's measured level each pre-season. A first attempt also tied the free-agent quality ceiling to that level. That fed creep (tier 3 rose to 13.1), so it was reverted.
- **Unemployed manager pool kept growing** (20 → 90), because every vacancy added two candidates. Now one is added, and unemployed managers retire sooner.
- **Rule 1 ignored the 8-match protection.** Fixed, with a test.
- **Big names won every job.** Reputation had no upper limit in the score, so a 7,000-reputation manager beat everyone for a third-tier post. Fit now peaks at the club's level.
- **A board re-hired the manager it had just sacked** (13 days later). Now excluded for two years.
- **A sacked player was approached by the club that had just sacked them.** Fixed.
- **Collection modified during manager retirements.** A vacancy creates a new candidate inside the loop. The loop now iterates over a snapshot.

### Known limits and next tuning items

- **Clubs only get richer.** Every club's balance grows: the poorest has £22m after 20 seasons, and wage spend is often 50–60% of budget. Transfers and stadium projects (S1c) are the intended money sinks. Recheck the finance pillar after S1c.
- **An underperforming manager can stay out of work for years.** In `career --seed 42` the player, 0.32 points per game below expectation, gets approaches but no offer in five years. This is defensible ("honest board"), but it may feel harsh. Consider lower-league or caretaker offers when out of work for long.
- **Ability creep** is unchanged from S1 (+1.3 in tier 1, +1.7 in tier 3 over 20 seasons). Add a drift limit to the plausibility checks when development is rebalanced.
- **AC-11 uses a free-agent signing,** not a transfer bid. The bid version comes with the transfer market in S1c.
- **Dismissal compensation is posted as club expense only.** The player has no personal finances.

## Next slice

S1c (transfers, loans, AI buying and selling, scouting, stadium expansion) and S2 (SQLite persistence) can now start. S1c adds the money sinks the finance pillar needs.
