# Slice S1c: Market and Stadium

S1c adds the transfer market, loans, scouting accuracy and stand expansions to the headless simulation. It builds on S1 (the core simulation) and S1b (staff, delegation, board and career). The acceptance criteria are AC-13 to AC-18 in [[Milestones and Acceptance Criteria|Milestones-and-Acceptance-Criteria]], plus the transfer-bid version of AC-11.

## Scope

| In S1c | Later |
|---|---|
| Bids for contracted players, in the window only: checked against the transfer budget, the wage budget, the player's wage demand and whether he will drop a division | Negotiation rounds, sell-on clauses, add-ons, instalments (M2) |
| AI sellers accept at their asking price or reject and name it; they won't sell below their minimum in a position | Player agents and personal terms (M2) |
| Atomic transfers: fee moved once, 10% agent fee, old contract ended, new one signed, history kept | Loan recall clauses, loan-to-buy options |
| Valuation by ability, age, potential (young players) and contract left; asking price higher for the three best players, lower when listed or in debt | Release clauses |
| Transfer list for the player's own players | Scouting assignments and reports (M2) |
| Season-long loans with a wage share; players return on 30 June | International transfers, work permits |
| Scouting accuracy from the chief scout's judging, stable within a season | Other facility projects (training ground, youth academy) |
| Recruitment delegate: bids within the approval limit, decisions above it, answers to offers and loan requests | |
| AI market on Wednesdays in each window and on deadline day: buy for the weakest position, list surplus, loan young fringe players | |
| Stand expansion: quote, payment, partial closure, completion; board approval above the manager's authority; AI clubs expand when they sell out | |
| Free agents can be signed at any time (AC-15) | |

## Rules

### Bids and transfers

A bid is checked in this order, and the first failure is the reason given: the player exists and is under contract elsewhere, he is not on loan, the window is open, the contract is 1 to 5 years, the fee is positive and within the transfer budget, the wage fits the wage budget, the wage meets his demand, and he is willing to join (a player won't drop to a lower division if he is more than 1.5 above its level). Then the selling club decides.

An AI seller rejects a bid that would leave it below its minimum in the position (2 GK, 7 DF, 6 MF, 4 FW). Otherwise it accepts at its asking price, or rejects and names that price.

A completed transfer is one ledgered operation (`transfer:{id}`): the fee leaves the buyer and reaches the seller once, the buyer pays a 10% agent fee (money that leaves football), the buyer's transfer budget falls by the fee, the seller's rises by half of it, the old contract is terminated and a new one signed, and the move is added to the transfer history and the news.

### Valuation

Value = £60,000 × 1.6^(ability − 6), using the average of ability and potential for players aged 23 or under when that is higher. Age factor: 1.2 (≤23), 1.0 (≤28), 0.7 (≤30), 0.45 (≤32), 0.25 (older). Contract factor: 0.35 + 0.3 per year left, capped at 1. Rounded to £5,000.

Asking price: value × 1.6 for one of the club's three best players, × 0.8 if listed, otherwise × 1.15; a further × 0.85 when the seller is in debt.

### Loans

A loan runs to 30 June. The borrower pays a share of the wage; the parent pays the rest and keeps the contract. AI parents lend players who are 21 or younger, outside their best 16, or listed, and want at least half the wage paid. All loans end on 30 June, before contract expiries.

### Scouting

A club knows its own players exactly. For others it sees an estimate with a Gaussian error of standard deviation (21 − judging) / 5: about 3.4 with no scout, 2.2 at 10 and 0.6 at 18. Potential has 1.3 times that error. The estimate is seeded by club, player and season, so the same report comes back all season. AI clubs shortlist and rank targets on these estimates.

### Delegation

The chief scout runs the market for the player's club under the S1b delegation modes. Bids within the approval limit (the fee) go ahead and are logged; above it, or in Ask me, a `MakeBid` decision is created and Continue stops. Offers for the player's players and loan requests become decisions in Manual and Ask me. In Automatic he rejects bids for the three best players and anything below the asking price, and accepts the rest.

### AI market

On market days (Wednesdays in July, August and January, and on 31 August and 31 January) each AI club:

1. Lists players beyond the 24th in its squad (age 22+), and its best-paid non-key player when over the wage budget.
2. With a 40% chance, and at most two signings per window, looks for an upgrade at its weakest position: up to six affordable players judged at least 1 better than its weakest starter there, and bids the asking price for the best.
3. Loans one young fringe player (up to two a window) to a lower-division club with fewer than 26 players.

### Stadium

| Tier | Cost per seat | Manager's authority |
|---|---|---|
| 1 | £2,500 | £10m |
| 2 | £1,000 | £2m |
| 3 | £600 | £1m |

Build time is 40 days plus a day per 25 seats, so 2,000 seats take 120 days. The cost is paid once from the balance (`project:{id}`, Construction). Half the stand closes while work goes on. On completion the seats are added, the stand reopens and the inbox tells the player.

Above the manager's authority the board decides. It keeps a cash reserve of projected season revenue × (0.1 + prudence / 50) and needs confidence of at least 40. The answer gives the reason either way.

AI clubs that sold out (95% of capacity) at least three home matches in four last season expand their smallest stand in mid-June to meet demand, up to 10,000 seats, if their board would approve.

## Results

### Tests

**72 of 72 pass.** Coverage: 97.7% of lines, 90.0% of branches.

| Group | Tests |
|---|---|
| Transfers | AC-13 fee once, contracts swapped, history; AC-14 budget; AC-15 window, with free agents still signable; the order of bid checks; AI seller counter-price and minimum per position; valuation rules |
| Delegation | AC-11 (bid): the chief scout asks above the limit and Continue stops; bids within the limit; Manual does nothing; offers for the player's players in Ask me and Automatic; transfer list |
| Loans | Wage shares, parent keeps the contract, no bids for loanees, return on 30 June; loan requests to the player's club, loaning out |
| Scouting | Better scouts judge more accurately; own players exact; stable reports |
| Stadium | AC-16 paid once, under construction, capacity down; AC-17 +2,000 seats and a bigger gate than was possible before; AC-18 board rejects on reserve or confidence and approves with reasons; validation |
| World | A full season of AI trading: fees match postings, every loan ended, structure intact |

### Benchmark

`benchmark --seasons 20 --seed 1`: **Plausibility PASS.**

| Metric | S1c | S1b |
|---|---|---|
| Non-match day | avg 0.73 ms, p95 2.61 ms | avg 0.55 ms, p95 1.47 ms |
| Match day | avg 2.05 ms, p95 5.02 ms | avg 1.97 ms, p95 4.47 ms |
| Week | avg 6.0 ms, p95 22.4 ms | avg 4.8 ms, p95 14.0 ms |
| Season | avg 0.33 s, max 0.59 s | avg 0.27 s, max 0.46 s |
| Peak working set | 119 MB | 121 MB |

The extra time is the weekly market day.

| Check | Result |
|---|---|
| Transfers between clubs | 65–81 a season (about one per club), fees £200m rising to £640m a season |
| Loans | 1–67 a season, usually under 25 |
| Stand expansions | 0–8 completed a season |
| Dismissals | 221 in 20 seasons; manager coverage 99.3% |
| Clubs in debt | None |
| Best-XI ability drift | Tier 1: 14.6 → 15.9; tier 3: 9.9 → 11.5 (as before) |

A new plausibility check fails the benchmark if fewer than a quarter as many transfers as there are clubs happen in a year.

### Problems found and fixed during verification

- **Two S1b tests assumed no club would sign a free agent.** With a real market, an AI club that sells defenders now signs him. The tests now check that the player's club didn't sign him.
- **Unknown player IDs threw an exception in bids.** Lookups now go through `World.FindPlayer`, which returns null.
- **Loans were rare** because only clubs below the 24-player target could borrow. The limit is now 26.

### Known limits and next tuning items

- **Clubs still only get richer.** The poorest club has £23m after 20 seasons. Agent fees and stadium projects take money out, but budgets are still set from revenue, so balances keep growing. Next: boards should release more of a healthy balance into transfer budgets, and running costs should grow with ground size.
- **Transfer fees inflate** from £200m to £640m a season. That follows the balances and ability creep; recheck when finances are rebalanced.
- **Every transfer is at the asking price.** There is no negotiation and no counter-offer loop for AI buyers.
- **Loans are uneven**: one season had 67, others 1–5. Hosts depend on how many squads are below 26.
- **Contract renewals** are unchanged from S1/S1b.

## Next slice

S2 (SQLite persistence) can start now. The new state (transfers, loans, projects, listed flags) is already in the world hash.
