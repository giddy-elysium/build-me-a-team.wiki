# Design Brief and the Normal Week

## Pitch

You run a football club: the first team, the money, the staff and the stadium. The board hires you, gives you a budget and expectations, and can sack you. When they do, the world carries on and so does your career. You look for another job in the same living world.

Clubhouse is **illustrated**: the ground, campuses, estate and calendar are drawn, alongside an inbox, tables, reports and live match commentary. Its depth comes from systems that interact; the pictures show those systems at work. (This replaces the original text-first brief: owner's decision, December 2026.)

## Pillars

1. **Consequences you can see.** Every decision shows up somewhere you can read: a report, a table row, an inbox message, a line of commentary.
2. **Manage everything or delegate almost everything.** Both styles are first-class. Delegates make decisions within limits you set, and they report back.
3. **A persistent world.** Every club is simulated. Clubs keep their history, money and people across seasons and across your job changes.
4. **Honest board.** Expectations fit the club's circumstances. Feedback is specific, and any dismissal is explained.
5. **Fast.** Pressing Continue should feel instant, and a season can be simulated in seconds.

## The player's role

| Area | Player authority (within the board's budget) | Default delegate |
|---|---|---|
| First team | Selection, tactics, substitutions, captaincy | Assistant manager |
| Recruitment | Shortlists, bids, loans, sales | Director of football (or chief scout in M1) |
| Contracts | Renewals, wages, release clauses | Director of football / assistant |
| Training | Weekly focus, intensity, individual plans | Head coach |
| Academy | Intake decisions, promotion to first team | Head of youth development |
| Medical / sports science | Rehab speed vs. risk, load management | Head physio |
| Finance | Wage/transfer budget split within the board total | Club secretary (finance) |
| Commercial | Ticket prices, sponsorship negotiations (M2+) | Commercial manager |
| Facilities / stadium | Stand upgrades and maintenance | Stadium manager |
| Staff | Hire and fire **all** employees, set wages within the wage budget | — (the player always approves hires above limits) |

The **board** sits above the player. It sets the total budget and the expectations, approves anything over the player's authority (for example a stadium project above a cost threshold), and decides whether to dismiss the player.

## Delegation model

Each department has:

- **Delegate**: the staff member responsible. If the role is vacant, the department runs at reduced quality and the inbox warns you.
- **Mode**:
  - **Manual**: you do everything. Prompts appear in the inbox.
  - **Ask me**: the delegate proposes and you approve or reject.
  - **Automatic**: the delegate acts and tells you.
  - **Automatic (silent)**: the delegate acts and the action appears only in the department log.
- **Approval limit**: a money threshold. Above it, the delegate asks even in Automatic mode.
- **Review**: every delegated decision appears in the department log with a reason. You can take control at any time, and switching to Manual takes effect immediately.

How good a delegate's decisions are depends on their attributes:

- a poor assistant picks tired players
- a poor scout misjudges ability
- a poor physio rushes returns and causes re-injuries

## The normal week of play

The calendar ticks one day at a time. A typical in-season week with one match:

| Day | What happens (simulated) | What the player sees / does |
|---|---|---|
| **Mon** | Recovery training. Injury assessments. Staff reports generated | Inbox: medical report, last match analysis, board/fan reaction. Pick this week's training focus |
| **Tue** | Main training session. Development ticks for every player. Scout assignments progress | Respond to transfer offers, contract requests and staff applications. Check scout reports |
| **Wed** | Training. **Midweek fixtures** if scheduled (other clubs too). Transfer negotiations resolve | Make or answer bids. Adjust delegation if needed |
| **Thu** | Tactical training. Opposition report produced by the analyst or assistant | Read the opposition report. Set tactics |
| **Fri** | Light session. Pre-match press summary. Match squad auto-suggested | Confirm the line-up and substitutes |
| **Sat** | **Matchday.** All league fixtures are played. Gate receipts are booked. Cards and injuries are logged, and bans are applied | Live text commentary or an instant result. Make substitutions and tactical changes. Post-match stats |
| **Sun** | Rest. AI clubs review squads. Board confidence updated weekly | Weekly summary: table, finances, board confidence |
| **Month end** | **Wage run** (idempotent). Commercial income. Facility progress | Finance report |

**Continue** advances day by day until something needs the player:

- a match the player has chosen to watch
- an "ask me" decision
- a deadline
- an offer or bid
- board feedback
- a stand finishing construction

Delegated, low-importance items do not stop time.

## Off-season flow

1. Last league round ends and the champions are crowned.
2. **Season rollover** (an idempotent, resumable job): finalise tables, record honours, move clubs between divisions, recalculate budgets and expectations, generate fixtures.
3. 30 June: contracts expire and retirements are processed.
4. Youth intake (fixed date per nation).
5. Transfer window open. Pre-season friendlies come later.
6. Board meeting: new objectives and budget, which the player can accept or negotiate within limits (M2).

## Out of a job

If sacked, the player becomes **unemployed but still in the world**:

- Continue keeps advancing time and the world keeps simulating.
- A **Jobs** screen lists vacancies. The player can apply to any of them.
- Clubs consider the player's reputation, record, experience and how well their ambition matches.
- Offers arrive by inbox. Accepting one moves the career to the new club, which keeps its own squad, finances and history.

## Matchday

- Before the match: line-up, substitutes, formation, roles, team instructions (pressing, tempo, defensive line), set-piece takers (M2).
- During the match:
  - text commentary at selectable speed, or instant result
  - a live stats panel (shots, on target, possession, xG, cards, fatigue)
  - substitutions and tactical changes
- **One event stream.** The engine produces typed `MatchEvent`s. Commentary text, statistics, player ratings, injuries, cards and the resulting suspensions are all *derived from the same events*, so they can never disagree.

## Stadium

- A four-stand screen with selectable stand icons (N, E, S, W).
- Each stand shows capacity, condition (%), construction status (none / under construction / closed) and closure reason.
- Later (proposed M6): corners, tiers, roofs, land and facilities around the ground. See [[Club Grounds and Footprint|Club-Grounds-and-Footprint]].
- A playable upgrade in M1: **Expand stand**. It has a cost and a duration in days, and the stand is partly or fully closed during the work (capacity reduced). On completion capacity increases and matchday income follows.
- The board must approve projects above the player's authority limit.

## What is deliberately out of the first release

- Match graphics, illustrations and animation.
- Cups, play-offs and continental competitions. The data model allows for them.
- Press conferences, player interaction conversations, international management.
- Owner takeovers, multi-nation worlds. The scale architecture allows for them.
