# Plan: M4 Competitions

**Status:** planned, not started. **Depends on:** [[M1|Plan-M1-First-Playable]]; the feeder tier uses Light detail from [[M3|Plan-M3-Scale-Foundations]]. **Leads to:** [[M5|Plan-M5-Multi-Nation-World]].

M4 adds the competitions a season needs besides the league: a domestic cup, promotion play-offs and a non-league feeder tier. It also gives the engine extra time and penalties. The machinery built here (draws, knockout rounds, two-legged ties, neutral venues) is what continental competitions reuse in M5.

## Where we start

- League rules are configurable per competition ([[League Format and Board Oversight|League-Format-and-Board-Oversight]]), and the data model already allows other competition types.
- Matches are 90 minutes plus added time. No extra time, no penalties.
- Promotion and relegation use fixed slots. The league page already plans play-offs for tier 3 (positions 3 to 6) and a regional feeder.

## Slices

### M4a: Extra time and penalties in the engine

- Extra time: two halves of 15 minutes with added time, a fourth substitute and a further window (configurable per competition).
- Penalty shoot-out: five each then sudden death, taken in an order the manager or assistant chooses, resolved from finishing, composure (or finishing until a composure attribute exists) and the keeper. Every kick is an event, so commentary and statistics follow.
- The live match centre shows extra time and the shoot-out.

### M4b: The domestic cup

- **Entry by tier**: the lower tiers enter in the first round and the top tier later. Byes when numbers are uneven.
- **Draws** use a seeded random stream, so they replay. A draw is an inbox item for the player's club and shows in the calendar.
- **Ties**: one match, then a replay or extra time and penalties, set per round in the rules.
- **Prize money** per round, gate shared between clubs, and TV money for televised ties.
- **The calendar**: midweek rounds, fixture congestion (fitness, rotation), and a postponed league match when a replay needs the date.
- **Board objectives** can include the cup.

### M4c: Play-offs

- Tier 3 by default: 3rd v 6th and 4th v 5th over two legs, then a final at a neutral venue.
- Configurable per boundary: number of clubs, legs, away goals, extra time and penalties.
- Rollover waits for the final. The promoted club, its income and its board expectations update as for automatic promotion.

### M4d: Non-league feeder tier

- One or more regional divisions below tier 3, at Light detail (M3b), so they cost little.
- Promotion into tier 3 and relegation out of it.
- Players and managers move between the feeder and the league (free agents, loans, young players).
- A manager out of work for long can take a feeder job (links to M1a's lower-league offers).

## New acceptance criteria

**AC-70 Cup ties always finish.** *Given* a cup tie level after 90 minutes, *when* the round's rules say extra time and penalties, *then* the tie ends with a winner, the shoot-out kicks are events, and statistics and commentary agree with them.

**AC-71 Draws replay.** *Given* the same save and journal, *when* a cup draw is replayed, *then* the pairings are identical.

**AC-72 The cup completes every season.** *Given* 20 seasons, *then* every cup has a winner, every club entered played until knocked out, and no club played two matches on one day.

**AC-73 Play-offs promote.** *Given* a finished tier-3 season, *when* the play-offs run, *then* the winner of the final is promoted with the automatic places, the losers stay, and division sizes are kept.

**AC-74 Feeder movement.** *Given* a finished season, *when* rollover runs, *then* clubs move between tier 3 and the feeder as configured, and the feeder's results are plausible at Light detail.

**AC-75 Congestion matters.** *Given* a club with three matches in seven days, *when* it fields the same eleven each time, *then* average fitness and performance drop compared with a rotated squad.

## Exit checklist

- AC-70 to AC-75 pass; earlier criteria still pass.
- Plausibility checks: the cup winner is not always a top-tier giant (some upsets), and play-off winners come from all four places over 20 seasons.
- Golden saves from earlier versions load, with a cup and play-offs added from the next season.
- A hand-played season with a cup run and a play-off.

## Risks and open questions

- Replays or extra time straight away? Configurable either way; which is the default?
- A league cup as well as the main cup? It can reuse M4b with different rules.
- Does the feeder need Light detail first (M3b), or can it start at Full while the world is small?
