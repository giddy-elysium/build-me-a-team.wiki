# Plan: M6 Grounds and Footprint

**Status:** M6a in review ([PR #21](https://github.com/giddy-elysium/build-me-a-team/pull/21)). **M6b to M6e are replaced** by the seven phases on [[Infrastructure Design|Infrastructure-Design]], which widens M6 into stadium facilities, a 50×50 estate, training and academy sites, construction with contractors and planning, financing and relocation. The slices below are kept for history. **Depends on:** [[M2|Plan-M2-Department-Depth]] (training and academy give facilities something to improve). The design is on [[Club Grounds and Footprint|Club-Grounds-and-Footprint]], with the "Ground 1" mockup on the [design canvas](https://claude.ai/artifact/UGavWDwwX2NoiwrMgd3sjW).

M6 grows the club beyond the pitch. You build the stadium up stand by stand, buy the land around it one plot at a time, and choose what to build there. Every project costs money and time and gives something back, so the choices are about priorities. The design page holds the rules and placeholder figures; this page splits the work into slices.

## Where we start

- Four stands (North, East, South, West) with capacity, condition and status, and stand expansion projects with cost, build time, closed seats and board approval (S1c).
- The stadium page shows the stands, crowds and building work (S3b).
- AI clubs expand stands when they sell out (`Stadium.AiExpansions`).

## Slices

### M6a: The stadium model

- **Corners** (NE, SE, SW, NW): empty at first; filling one adds seats and joins the two stands next to it.
- **Tiers**: a second tier adds many seats and closes half the stand while it is built.
- **Roofs**, and **atmosphere** per stand, raised by roofs and filled corners. Atmosphere feeds home advantage and attendance a little.
- The model must stay open to more than four sides and two tiers.
- Migration: existing stands become the four sides, with empty corners and no roofs.

### M6b: The land

- A **grid** around the ground. Each plot is **owned**, **for sale** (with a price) or **town** (not for sale).
- Ask the board to buy a plot; it judges the price against its cash reserve and confidence.
- Grid size and layout differ by club: a city club is hemmed in, a new-town club has room.
- Edges can carry a road or a railway line.

### M6c: Facilities

From the design page: training pitch, academy (centre of excellence), club shop, hotel, car park, fan zone and bar, and a railway station with the council. Each one has plots, cost, build time, yearly upkeep, effect and payback. Effects feed existing systems:

| Facility | Feeds |
|---|---|
| Training pitch | Training (M2a): development speed, fewer training injuries |
| Academy | Youth intake quality (M2b) |
| Club shop, hotel, car park, fan zone | Commercial income (M2e), match-day income, attendance |
| Railway station | Away fans, catchment, the town's reputation |

Facilities age and need refurbishing, as stands do (open question on the design page).

### M6d: The decision matrix and the ground screen

- A **decision matrix**: the projects side by side with cost, build time, upkeep, what each gives, payback, and the board's view ("keen", "wary if in debt", "only at big clubs").
- A **ground screen**: the grid drawn from above with stands, corners, plots and facilities. Pick a plot or stand to see what can be built there.
- Building is a journalled command, like stand expansion today.

### M6e: AI clubs and balance

- AI clubs use the same rules: expand when they sell out, buy land when they are rich, build what fits their size and finances.
- Balance the placeholder figures with the 20-season benchmark: facility spending is a real money sink (it helps the "clubs only get richer" problem), and payback times match the table.

## New acceptance criteria

**AC-80 Corners join stands.** *Given* an empty corner between two stands, *when* the infill completes, *then* capacity rises by the project's seats and the corner is part of both stands' atmosphere.

**AC-81 Buying land.** *Given* a plot for sale and a board that can afford it, *when* the player asks to buy it, *then* the board decides with a reason, and on approval the price is paid once and the plot is owned.

**AC-82 Facilities need plots.** *Given* a facility that needs two plots, *when* the player has one free plot, *then* it can't be started, and the reason says so.

**AC-83 Facilities pay off as stated.** *Given* each income facility at an average club, *when* seasons are simulated, *then* its payback falls within the matrix's range.

**AC-84 The academy raises the intake.** *Given* two identical clubs, one with an academy, *when* 10 intakes run, *then* the academy club's intakes are better on average.

**AC-85 AI clubs build sensibly.** *Given* 20 seasons, *then* AI clubs build facilities, none goes bankrupt from building, and richer clubs have more facilities than poorer ones.

## Exit checklist

- AC-80 to AC-85 pass; earlier criteria still pass.
- Golden saves load with the new stadium model and an initial grid per club.
- The decision matrix's figures come from the benchmark, not placeholders.
- A hand-played career that builds at least three facilities.

## Open questions

From the design page, still open:

- How big is the grid, and how does it differ by club?
- Can plots be sold again?
- Does the town's reputation, or the community, become a measure of its own?
