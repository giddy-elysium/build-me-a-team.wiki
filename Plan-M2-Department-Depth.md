# Plan: M2 Department Depth

**Status:** planned, not started. **Depends on:** [[M1|Plan-M1-First-Playable]]. **Leads to:** [[M6|Plan-M6-Grounds-and-Footprint]].

M2 gives every department real decisions. In M1 a department is mostly a quality number and a delegation setting. In M2 each one has choices with trade-offs, a delegate who makes those choices in your style when you let them, and reports that explain what happened. The departments come from the [[design brief|Design-Brief-and-Normal-Week]].

## Rules for every slice

- **Delegation first.** Every new decision has a delegate, works in Manual, Ask me and Automatic, and is logged with its reason.
- **One command per decision**, journalled, so replays and bug reports keep working.
- **AI clubs use the same rules** silently (inbox items only for the player's club).
- **A save migration per slice.** The save format is frozen from the M1 release, so each slice that adds state adds a schema version, a migration and a golden save.
- **Balance with the benchmark.** Each slice adds plausibility checks for what could drift.

## Slices

### M2a: Training

- A weekly **focus** (fitness, attacking, defending, tactical, set pieces, recovery) and **intensity** (light, normal, hard).
- **Individual plans** for a player: an attribute to work on, or a new position.
- Effects: development speed and direction, fitness, training injuries (hard intensity and low fitness raise the risk), match sharpness.
- Delegate: first-team coach. Monday's inbox shows the week's plan and last week's effect.

### M2b: Academy

- **Youth intake quality** depends on the head of youth development and the academy facility level (a number now; the academy building arrives in M6).
- **Youth contracts** (scholarships), released or offered a first professional deal at 18.
- Promote to the first team, or loan out for experience.
- Delegate: head of youth development. The March intake report ranks the intake with the head of youth's opinion.

### M2c: Scouting

- **Assignments**: a scout covers a region, a competition, a position, or a named player for a set time.
- **Knowledge**: every player starts unknown to you. Reports raise knowledge, which narrows the error on abilities (S1c's error by scout quality becomes per player and grows over time).
- **Scouting staff**: a chief scout plus up to N scouts, each with a cost.
- Delegate: chief scout. A shortlist and reports arrive in the inbox.

### M2d: Medical

- **Injury types** with typical lay-offs and body areas, and a chance of recurrence.
- **Rehab choices**: rush back (shorter, more risk of recurrence) or cautious.
- **Load management**: the physio flags players at risk after many minutes in a short time; resting them lowers injury risk.
- Delegate: head physio. A Monday medical report.

### M2e: Commercial

- **Ticket pricing** per stand with a demand curve: higher prices, fewer fans; atmosphere and the board's view of pricing.
- **Sponsorship**: shirt and stadium deals offered by companies of different sizes, for a number of seasons, with performance bonuses.
- A new staff role: **commercial manager** (quality sets the offers).
- Delegate: commercial manager.

### M2f: Contracts and transfers

- **Contract clauses**: release clause, relegation wage cut, promotion wage rise, appearance bonus, sell-on percentage, yearly rise.
- **Negotiation**: counter-offers from players, agents and clubs instead of take-it-or-leave-it (S1c and S3b limits). Agent fees.
- **Transfer instalments**: a fee paid over up to three years, with the board judging the future commitment.
- Delegate: director of football or assistant, by role.

### M2g: Board meetings

- Ask the board for more transfer or wage budget, a facility, or to change an objective. The answer depends on confidence, finances and the board's character, and asking too often costs confidence.
- A pre-season meeting where objectives can be negotiated within limits.

## New acceptance criteria

**AC-40 Training changes development.** *Given* two identical squads, one on a hard attacking focus and one on light recovery, *when* a season is simulated, *then* the first improves its attacking attributes more and has more training injuries.

**AC-41 Academy quality matters.** *Given* two clubs differing only in head of youth and academy level, *when* 10 intakes run, *then* the better club's intakes have higher average potential.

**AC-42 Scouting knowledge narrows the error.** *Given* an unknown player, *when* a scout is assigned to him for several weeks, *then* the error on his displayed abilities shrinks with each report.

**AC-43 Rushed rehab is riskier.** *Given* many identical injuries, *when* half are rushed, *then* the rushed group returns sooner and suffers more recurrences.

**AC-44 Ticket prices trade crowd for income.** *Given* one club's home matches, *when* prices rise, *then* attendance falls and income per fan rises, as the demand curve says.

**AC-45 Clauses apply.** *Given* a player with a relegation wage cut, *when* his club is relegated, *then* his wage drops by the clause on 1 July, once.

**AC-46 Instalments are paid once each.** *Given* a fee in three yearly instalments, *when* three years pass (including a save and load), *then* each instalment moves exactly once.

**AC-47 Every new decision delegates.** *Given* each new department in Automatic, *when* a season runs with no player input, *then* the delegates make every decision and log each with a reason.

## Exit checklist

- AC-40 to AC-47 pass, and the earlier criteria still pass.
- Golden saves from M1 and every M2 version load.
- 20-season plausibility and the `careers` run pass with the new checks.
- A hand-played season using every new department.

## Risks and open questions

- Seven slices widen the game a lot. Training, medical and contracts touch the most systems, so they go first; commercial and board meetings can move to a later release.
- Which new staff roles to add (commercial manager, extra scouts, analyst)? Each adds wages and candidates to the staff market.
- Negotiation needs a small, readable model (offer, counter, walk away) so delegates can use it too.
