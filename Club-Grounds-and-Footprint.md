# Club Grounds and Footprint

**Status:** idea for a later milestone (proposed M6, after M2 department depth). Nothing here is built yet. The mockup is "Ground 1" on the [design canvas](https://claude.ai/artifact/UGavWDwwX2NoiwrMgd3sjW).

The club grows beyond the pitch. You build the stadium up stand by stand, buy the land around it one plot at a time, and choose what to build there: training pitches, an academy, a hotel, a club shop, even a share in a railway station. Each project costs money and time and gives something back, so the decisions are about priorities, not just whether you can afford it.

## The stadium

| Today (S1c) | Proposed |
|---|---|
| Four stands: North, East, South, West | Four stands plus four corners: **NE, SE, SW, NW** |
| Expand a stand: more seats, part closed while built | Expand, add a **second tier**, add a **roof**, or **fill a corner**, which joins two stands |
| Capacity and condition per stand | Also atmosphere, which roofs and filled corners raise |

A corner starts empty. Filling it adds seats and joins the two stands next to it. Tiers add many seats but close half the stand while they're built. The board approves big projects, as it does today.

## The land

- The ground sits on a **grid**. **One plot is one grid square.**
- Each plot is **owned**, **for sale** (with a price), or **town** (not for sale, at least for now).
- You ask the board to buy a plot; the board judges the price against its cash reserve and confidence.
- An owned plot holds one facility. A few large facilities take two plots.
- A railway line or road can run along an edge. Some projects (a station) need the council as a partner.

## Facilities

The figures are placeholders, to be balanced with the benchmark.

| Project | Plots | Cost | Build time | Upkeep a year | What it gives | Pays back |
|---|---|---|---|---|---|---|
| Training pitch | 1 | £400k | 4 months | £30k | Faster player development; fewer training injuries | On the pitch |
| Academy (centre of excellence) | 2 | £1.8m | 10 months | £250k | Better youth intake each March; sell-on fees | 5–8 years |
| Club shop | 1 | £350k | 3 months | £40k | Merchandise income, more on match days | 2–3 years |
| Hotel | 1 | £2.6m | 14 months | £180k | Income all year; better at bigger clubs | 6–9 years |
| Car park | 1 | £150k | 1 month | £10k | Match-day income; slightly higher attendance | 2 years |
| Fan zone and bar | 1 | £300k | 3 months | £60k | Supporter mood; match-day income | 3–4 years |
| Corner infill | 0 | £900k | 5 months | £20k | +900 seats; joins two stands | 4–6 years |
| Second tier | 0 | £3.2m | 9 months | £60k | +2,400 seats; half the stand closed while built | 7–10 years |
| Railway station (with the council) | 1 | £4.5m share | 2 years | £0 | More away fans; bigger catchment; town reputation | 10+ years |

## Decision matrix

The game shows each project side by side, so the player can make good early decisions:

- cost and build time
- yearly upkeep
- what the project gives
- payback time
- the board's view (for example "keen", "wary if in debt", "only at big clubs")

A struggling club should see that a car park pays back fast and a hotel doesn't. An ambitious club should see that an academy is a long bet.

## How it fits the design

- Every project is a `GameCommand`, so it is recorded in the journal and replays like any other player action.
- Facilities feed existing systems: development (training pitch), youth intake (academy), finances (shop, hotel, car park), attendance and atmosphere (stands, corners, station).
- AI clubs build too, using the same rules: they expand when they sell out and buy land when they're rich.
- Saving: the plot grid and facilities become new saved state, so they need a save schema version and a migration (see [[Slice S2: Persistence|Slice-S2-Persistence]]).

## Open questions

- How big is the grid, and does it differ by club? (A city club is hemmed in; a new-town club has space.)
- Can plots be sold again?
- Do facilities age and need refurbishing, as stands do?
- Does the town's reputation, or the community, become a measure of its own?
